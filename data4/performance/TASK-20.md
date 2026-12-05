# Task 20 — Developer A vs. Developer B

## 1. Same result?
Rows returned by A: 15044 
Rows returned by B: 15044 
How I proved they are identical: I used EXCEPT in both directions to compare the two result sets. Both queries returned zero rows, proving that they return the same results.




## 3. Operators (every operator: what it does, why SQL Server chose it)
DeveloperA
->Index Scan — Enrollments
   Physical ->Reads the nonclustered index on Enrollments to retrieve student IDs

->Index Scan — StudentProfiles 
   Physical ->Reads the nonclustered index on StudentProfiles to retrieve student information.

->Hash Match 
   Physical ->Joins students with their enrollments using StudentId = Id.

->Stream Aggregate
   Physical ->Groups duplicate student rows produced by the JOIN and removes duplicates.

->Sort
   Physical ->Sorts the final result by StudentNumber and Id as requested by ORDER BY.
    

Developer B

->Index Scan — Enrollments
   Physical ->Reads enrollment index entries to check which students have enrollments.

->Index Scan — StudentProfiles
    Physical ->Reads student information from its nonclustered index.

->Stream Aggregate
    Physical ->Aggregates enrollment data to reduce repeated student IDs before the existence check.

->Parallelism
    Physical ->Redistributes rows between parallel threads.


->Hash Match
    Physical ->Checks whether a matching enrollment exists without returning multiple copies for a student.

->Sort
    Physical ->Sorts the final output by StudentNumber and Id.

->Parallelism
    Physical ->Combines rows from parallel threads into the final output.



## 4. Duplicate enrollments (where each plan removes them)

Developer A:

The INNER JOIN can produce multiple rows for a student who has multiple enrollments. The Stream Aggregate removes duplicate student rows before the final Sort.

Developer B:
The EXISTS condition checks whether at least one matching enrollment exists. SQL Server uses Hash Match (Right Semi Join) to implement this check, so multiple enrollments do not produce duplicate student rows.



###  Comparison

| Metric                    | Developer A                                    | Developer B                                                         |
|---------------------------|------------------------------------------------|---------------------------------------------------------------------|
| Returned rows             | 15,044                                         | 15,044                                                              |
| Physical reads            | 85,000                                         | 10,416                                                              |
| Average CPU time (ms)     | 406                                            | 437                                                                 |
| Average elapsed time (ms) | 682                                            | 333                                                                 |
| Main logical operators    | Inner Join, Aggregate, Sort                    | Semi Join, Aggregate, Sort                                          |
| Main physical operators   | Index Scan, Hash Match, Stream Aggregate, Sort | Index Scan, Stream Aggregate, Parallelism, Bitmap, Hash Match, Sort |



##Conclusion

Developer A uses INNER JOIN with Stream Aggregate to remove duplicate students, while Developer B uses EXISTS, implemented as Hash Match (Right Semi Join), to check for matching enrollments.

Both queries return the same 15,044 rows.

Developer B uses Parallelism and Bitmap filtering, while Developer A has a simpler execution plan.

Neither query is always faster. Performance depends on logical reads, CPU time, elapsed time, indexes, and data size.

