Sample CSV Format

| origin | origin_lat | origin_lng | destination | destination_lat | destination_lng | trip_date | trip_time | arrive_by | atis_mode | atis_accessible | expected_route_pattern | min_walk_seconds | max_walk_seconds | min_total_seconds | max_total_seconds |
|------|---------|--------|----------|----------|-----------|-----------|----------|-----------|------------|---------|--------|----------|------------|----------|----------|
|Upper West Side | 40.790566 | -73.971078 | Brooklyn | 40.719962 | -73.957979 | 2/7/18 | 10:08 AM | FALSE | BCXTFRSLK123 | FALSE | Hudson 2 4 | 100 | 1000 | 200 | 2000 |

Note: The expected route is the "route" column found in the leg attributes in the OTP response.
