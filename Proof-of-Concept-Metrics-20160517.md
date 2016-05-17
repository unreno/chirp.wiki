



Births Per Quarter Per Facility

```SQL
SELECT 
	CASE WHEN (GROUPING(o1.value) = 1) THEN 'total'
		ELSE o1.value 
	END AS yr,
	CASE WHEN (GROUPING(o2.value) = 1) THEN 'total'
		ELSE o2.value
	END AS qtr, 
	CASE WHEN (GROUPING(o3.value) = 1) THEN 'total'
		ELSE o3.value
	END AS alive, 
	CASE WHEN (GROUPING(o4.value) = 1) THEN 'total'
		ELSE o4.value
	END AS facility, 
	COUNT(*) AS count,
	( 5 * COUNT(*) * 100. / SUM(COUNT(*)) OVER()) AS [percent]
FROM dbo.observations o1 
JOIN dbo.observations o2 ON o1.chirp_id = o2.chirp_id
JOIN dbo.observations o3 ON o1.chirp_id = o3.chirp_id
JOIN dbo.observations o4 ON o1.chirp_id = o4.chirp_id
WHERE o1.concept = 'birth_yr' 
	AND o2.concept = 'birth_qtr'
	AND o3.concept = 'inf_liv'
	AND o4.concept = 'facility'
GROUP BY o1.value, o2.value, o3.value, o4.value
WITH ROLLUP
```


