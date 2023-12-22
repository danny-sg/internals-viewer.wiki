Internals Viewer loads database information entirely from the database pages.

# Step 1 - Metadata

SQL Server metadata is stored in a set of sys tables, some documented and visible, and some undocumented and only accessible using a [DAC connection](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/diagnostic-connection-for-database-administrators).

The process is as follows:

1. The Boot Page (Page 1:9) is read. The Boot Page field First Allocation Units Page (dbi_firstSysIndexes) gives the page address for the first data page of the Allocation Units table (sys.sysallocunits).
2. Allocation Units data is loaded. This data can be used to find other system objects. Using the Object Id/Index Id the First Page value points to the data location.

| Table           | Description                                                                  | Object Id | Index Id |
|-----------------|------------------------------------------------------------------------------|-----------|----------|
| sys.sysrowsets  | Underlying source for sys.partitions. Links allocation units and object ids  | 5         | 0        |
| sys.sysrscols   | Column (physical) layout/structure information                               | 3         | 0        |
| sys.syscolpars  | Column information                                                           | 41        | 1        |
| sys.sysschobjs  | Underlying source for sys.objects                                            | 34        | 1        |
| sys.sysclsobjs  | Class entities                                                               | 64        | 1        |
| sys.sysidxstats | Indexes                                                                      | 54        | 1        |
| sys.sysprufiles | Files                                                                        | 24        | 1        |

By this point information has been loaded about the database including files and objects.

# Step 2 - Database Allocations

Using the file information the GAM, SGAM, DCM, and BCM allocations are loaded. These allocation pages repeat at intervals if the file size is larger that the allocation interval. The full chains are loaded based on the file sizes.

Start pages are: GAM - Page 8, SGAM - Page 9, DCM - Page 16, and BCM - Page 17. These pages represent an extent (8 pages) per bit. An 8 KB page covers 63,904 pages (8 KB page size less page header + overhead). The pages repeat per interval.

The PFS (Page Free Space) chain is loaded starting from Page 1. The PFS uses one byte per page. The interval is 8,088 pages.

# Step 3 - Allocation Unit Allocations

IAM chains are then loaded for every allocation unit in the database. The metadata gives the First IAM Page which is followed via the Next Page in the Page Header to build the chain.

Internals Viewer now has all of the information it needs to display the Allocation Map, either in Allocation Units mode, Allocation Maps mode (GAM/SGAM/DCM/BCM), or PFS Mode.

