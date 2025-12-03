# Defination

Oracle Data Guard provides high availability, data protection and disaster recovery for Oracle databases by maintaining one or more standby databases (physical or logical) that receive and apply redo from the primary. 


##  Typical objects:

* Primary — the production DB.
* Physical Standby — exact block-for-block copy; applies redo.
* Logical Standby — open read/write with SQL apply (logical changes).
* Snapshot Standby — read/write for testing; can convert back.
* Broker (DGMGRL) — optional manager for configuration & failover.

## PHYSICAL STANDBY:
A physical standby database is an exact, block-for-block copy of a primary database. A physical standby is maintained as an exact copy through a process called REDO APPLY, in which redo data received from a primary database is continuously applied to a physical standby database using the database recovery mechanisms. So it will be always in sync with primary.
 This Standby database can be opened in read only mode (known as ACTIVE DATA GUARD), for reporting purpose. Most of the corporations use physical standby for dataguard configuration.

## LOGICAL STANDBY:
The logical standby database is kept synchronized with the primary database through SQL APPLY, which transforms the data in the redo received from the primary database into SQL statements and then executes the SQL statements on the standby database. So it contains same logical information as that of production, but physical structure of data can be different.

## SNAPSHOT STANDBY:
A snapshot standby database is a fully update-able standby database that is created by converting a physical standby database into a snapshot standby database. During this setup though it will receive logs from primary, but those redo won’t be applied to snapshot standby. Redo data received from the primary database is applied when a snapshot standby database is converted back into a physical standby database, after discarding all updates to the snapshot standby database. 
It provides an exact replica of a production database for development and testing purposes, while maintaining data protection all the times.

# Physical Standby vs Logical Standby 
<pre><html>
<body>
<!--StartFragment--><html><head></head><body>
Feature | Physical | Logical
-- | -- | --
Type | Block copy | SQL apply
Open Read/Write | ❌ | ✔
Compatible with all data types | ✔ | ❌
Best for DR | ✔ | ❌

</body></html><!--EndFragment-->
</body>
</html></pre>

#  Protection Modes 

* Maximum Protection — zero data loss, primary waits for redo to be written to at least one standby (can affect primary if standby unreachable).
* Maximum Availability — like max protection but primary doesn't hang if standby temporarily unreachable (prefers sync but can switch to async).
* Maximum Performance — default, redo sent asynchronously (best performance, some data loss possible).
<pre><html>
<body>
<!--StartFragment--><html><head></head><body>
Mode | Sync | Loss
-- | -- | --
Maximum Protection | SYNC | Zero
Maximum Availability | SYNC | Zero (if standby reachable)
Maximum Performance | ASYNC | Possible loss (default)

</body></html><!--EndFragment-->
</body>
</html></pre>


# Data guard Architecture 

<img width="1105" height="800" alt="image" src="https://github.com/user-attachments/assets/c5908e47-b5ea-44e3-bbc8-e8439a56b813" />


## 🧩 Data Guard Protection Modes (Data Loss Policy)

| Mode                  | Sync | Data Loss |
|----------------------|------|-----------|
| **Maximum Protection**   | SYNC | Zero |
| **Maximum Availability** | SYNC | Zero (if standby reachable) |
| **Maximum Performance**  | ASYNC | Possible loss (default) |

---

## ➕ Physical Standby vs Logical Standby

| Feature | Physical Standby | Logical Standby |
|---------|------------------|-----------------|
| Type | Block copy | SQL apply |
| Open Read/Write | ❌ | ✔ |
| Compatible with all data types | ✔ | ❌ |
| Best for DR | ✔ | ❌ |

