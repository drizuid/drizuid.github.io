---
title: 'Automating Phone Entitlements with SQL and PowerShell'
author: driz
date: '2026-12-22T18:32:53Z'
tags: ["CUCM", "SQL", "PowerShell"]
categories:
  - Cisco Unified Communications
  - sql
  - voice
draft: true
summary: I've been working on a project to replace the system that decides which users get a phone, which CUCM cluster they live on, and who pays for it. It takes an identity feed with millions of users, runs it against a set of rules, lets admins override the result, and hands the answer off to be provisioned into Active Directory. It's all SQL Server, PowerShell, and SharePoint lists. My first version hammered the SQL server badly enough that I couldn't run queries against it, so let's get into how it works and how I fixed that.
---

I've been working on a project to replace the system that decides which users get a phone, which CUCM cluster they live on, and who pays for it. It takes an identity feed with millions of users, runs it against a set of rules, lets admins override the result, and hands the answer off to be provisioned into Active Directory. It's all SQL Server, PowerShell, and SharePoint lists. My first version hammered the SQL server badly enough that I couldn't run queries against it, so let's get into how it works and how I fixed that.

The old system was retired unexpectedly, so a replacement was needed fast.

Note, this is a work project, so I've changed the table and column names and trimmed the code down to the interesting parts.

At a high level, each entitled user needs two values in AD. The first is a string that CUCM can use to work out where the user belongs, made up of the vendor/switch type, the cluster, and a billing code, something like `C_01_ABC123`. The second is their SIP address for Jabber, which is their mail nickname plus a domain that depends on the cluster. We added both to the AD user class with a small schema extension. Here is the flow
```
identity feed -> MIM -> Users table ----+
                                        |
SharePoint "Rules" list <-> Rules table +--> merge --> Entitlements table --> MIM --> AD
                                        |
SharePoint "Assignment" list            |
        -> Overrides table -------------+
```

MIM (Microsoft Identity Manager) handles both ends and belongs to another team, so my part is everything in the middle. The admins work entirely in SharePoint and never need to touch SQL.

**The rules**

A rule says that an organization, at an installation, optionally in a sub-organization, gets a certain cluster and billing code. The sub-org is optional, so a user can match two rules, one for the whole org and one for their specific sub-org. In that case I want the more specific one to win. `OUTER APPLY` with a `TOP 1` handles this nicely.

```sql
OUTER APPLY (
    SELECT TOP 1 *
    FROM Rules r
    WHERE r.Org = u.Org
      AND (r.Installation = u.Installation OR (r.Installation IS NULL AND u.Installation IS NULL))
      AND (r.SubOrg = u.SubOrg OR r.SubOrg IS NULL)
    ORDER BY CASE WHEN r.SubOrg = u.SubOrg THEN 1 ELSE 2 END
) AS rule_match
LEFT JOIN Overrides ovr ON ovr.upn = u.upn
```

It's `OUTER` rather than `CROSS` because I still need the users that match nothing. They may have an override, or they may have just lost their entitlement, and I need to know about both.

**The overrides**

There are always exceptions, so an admin can set the values for a single user and that beats the rules. This is done column by column with `COALESCE(ovr.Cluster, rule_match.Cluster)`, so if a column in the override is empty, the rule fills it in. The overrides table is also a temporal table, which means SQL keeps the history of every change for me without any extra code. When someone asks what a user had last month, I can actually answer.

**Losing an entitlement**

If someone changes organizations and no longer matches a rule, the simple thing would be to delete their row. The problem is that people move around, for example someone leaves active duty and comes back as a civilian or a contractor. This is really common, and they usually still need their old entitlement. Instead, I keep the row as it was and stamp a `PreservedSince` date on it. If they match again, the date is cleared. If they don't, a daily SQL Agent job purges anything that has been preserved for more than 90 days.

```sql
WHEN MATCHED AND (
       (source.NewCUCM IS NULL     AND target.PreservedSince IS NULL)      -- just lost it
    OR (source.NewCUCM IS NOT NULL AND target.PreservedSince IS NOT NULL)  -- got it back
    OR (source.NewCUCM IS NOT NULL AND ISNULL(target.CUCM, '') <> source.NewCUCM)
) THEN UPDATE SET
    target.CUCM           = COALESCE(source.NewCUCM, target.CUCM),
    target.PreservedSince = CASE WHEN source.NewCUCM IS NULL THEN GETDATE() ELSE NULL END
```

Pay attention to the first condition. Without the `PreservedSince IS NULL` check, every run would reset the date and nobody would ever reach 90 days. There is also a report, so the admins can see who is on the list before the purge gets to them.

**Where I hurt myself**

I wanted changes to apply right away, so I used triggers. I had one each for insert, update, and delete on the overrides table, and then the same three on the users table. Each one called the merge procedure, and the merge procedure processed everyone.

You can probably guess where this is going. Changing one override re-evaluated every user in the database. On top of that, my PowerShell script was writing overrides one row at a time, so 50 overrides meant 50 full merges. Meanwhile MIM was updating the users table on its own schedule and setting off the other triggers. The server was getting hammered and I couldn't run queries.

The fix was to tell the procedure who actually changed. I created a table type to hold a list of UPNs and gave the procedure an optional parameter.

```sql
CREATE TYPE UpnList AS TABLE (upn varchar(255) NOT NULL PRIMARY KEY);
GO
CREATE OR ALTER PROCEDURE ProcessEntitlements
    @Upns UpnList READONLY   -- empty/omitted = full run
AS
```

Then I replaced all six triggers with two, one per table. The users trigger is the more interesting one, because MIM touches plenty of columns I don't care about. A phone number or office change has no effect on an entitlement, so I only collect users where one of the relevant columns is different.

```sql
CREATE OR ALTER TRIGGER Trg_Merge_On_Users ON Users
AFTER INSERT, UPDATE, DELETE
AS
SET NOCOUNT ON;
DECLARE @Upns UpnList;

INSERT @Upns (upn)
SELECT x.upn FROM (
    -- new rows, or rows where a column we care about changed
    SELECT i.upn
    FROM inserted i
    LEFT JOIN deleted d ON d.uid = i.uid
    WHERE d.uid IS NULL
       OR EXISTS (SELECT i.Org, i.Installation, i.SubOrg, i.MailNickname, i.upn
                  EXCEPT
                  SELECT d.Org, d.Installation, d.SubOrg, d.MailNickname, d.upn)
    UNION
    -- deleted rows, and the old UPN if the UPN itself changed
    SELECT d.upn
    FROM deleted d
    LEFT JOIN inserted i ON i.uid = d.uid
    WHERE i.uid IS NULL OR i.upn IS DISTINCT FROM d.upn
) AS x
WHERE x.upn IS NOT NULL;

IF NOT EXISTS (SELECT 1 FROM @Upns) RETURN;   -- never fall through to a full run

EXEC ProcessEntitlements @Upns = @Upns;
```

There are a few things worth breaking down here.
* `EXISTS (SELECT ... EXCEPT SELECT ...)` compares all of the columns at once and treats two NULLs as equal, so there is no pile of `ISNULL` checks.
* `IS DISTINCT FROM` does the same for a single column, but it needs SQL Server 2022.
* The `RETURN` near the end matters the most. An empty list means "process everyone", so if nothing relevant changed and I didn't bail out, I'd be right back to a full run.

The merge itself has a trap as well. `MERGE` has a `WHEN NOT MATCHED BY SOURCE THEN DELETE` clause, which removes entitlements for users that no longer exist. If I only limit the source to my handful of UPNs, then every other row in the target is "not matched by source" and gets deleted. You need to limit the target too, which you can do with a CTE.

```sql
;WITH target_scope AS (
    SELECT e.*
    FROM Entitlements AS e WITH (HOLDLOCK)
    WHERE @Scoped = 0 OR e.upn IN (SELECT upn FROM @Upns)
)
MERGE target_scope AS target
```

I also put `OPTION (RECOMPILE)` on the end, since a plan built for three users is not the plan you want for a few million. Finally, I turned on `READ_COMMITTED_SNAPSHOT` for the database, so that someone reading a table isn't stuck waiting on MIM to finish writing to it.

**Getting the overrides out of SharePoint**

A trigger fires once per statement, not once per row, so the PowerShell needed to change as well. The script reads the pending items from the list through Microsoft Graph and validates each one. Does the user exist? Is the entitlement in the right format? Will it fit in the columns? Anything that fails gets its status set to `Failed - <reason>` so that the admin can see what went wrong without asking me.

The good ones are bulk copied to a temp table, followed by a single `UPDATE` for the rows that changed and a single `INSERT` for the new ones, all in one transaction. Now 50 overrides means two merges at most, and each only looks at the users involved. Rows that haven't changed are skipped, which makes it safe to run again. If SQL commits but the SharePoint status update fails, the item is picked up on the next run and nothing happens to it other than the status being corrected.

**Syncing the rules both ways**

Rules can be changed in the SharePoint list or in the table, and the two need to match. Adding and updating is easy enough, but deleting isn't. If a rule is in the table and not in the list, was it deleted from the list or was it just added to the table? You can't tell from looking at the two sides, so I keep a third table that records which rules are known to be in both.

* In the tracking table but missing from the list, it was deleted from the list, so delete it from the SQL table.
* In the tracking table but missing from the SQL table, it was deleted there, so delete it from the list.
* Not in the tracking table at all, it's new, so add it to the other side.

A link is only recorded once the write to SharePoint is confirmed. Otherwise a failed write would look like a deletion on the next run, and the script would helpfully delete a perfectly good rule.

I also don't trust it completely, so there is a guard. If the list comes back empty, or a single run would delete more than 25% of the tracked rules (or 10, whichever is larger), it throws an error, rolls back, and changes nothing.

```sql
IF @ToDelete > 0 AND (NOT EXISTS (SELECT 1 FROM #ListRules) OR @ToDelete > @Limit)
    THROW 50001, 'Delete guard tripped: too many deletions for one run, or the list is empty. Nothing was changed.', 1;
```

**What's left**

There are still some things to do. Clearing an entitlement in the Assignment list should remove the override, and right now it's rejected as a missing value. The script also still checks users against SQL one at a time during validation, which would be better as a single query.

If you take anything from this, a trigger that calls a procedure is fine, but make sure it only processes what changed. Test with a realistic number of rows too, because re-processing everyone looks perfectly fine when everyone is 20 test users.

I hope this is useful information, have fun!