# DOT Traffic Cameras
## About
This dataset contains all the NYC DOT traffic cameras, their location and their live camera footage url. You can find raw data (here)[https://www1.nyc.gov/html/dot/html/motorist/atis.shtml]

## DDL
```sql
CREATE TABLE dot_traffic_cameras.VERSION (
    content text,
    icon text,
    id text,
    latitude double precision,
    longitude double precision,
    title text,
    url text,
    geom geometry(Point,4326)
);
```