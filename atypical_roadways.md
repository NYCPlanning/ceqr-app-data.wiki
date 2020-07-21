# Atypical Roadways

## About
A roadway that is either elevated or depressed compared to the surrounding environment. Not on the same level. If site is 200 feet from an Atypical Roadway then this needs to be considered in the CEQR air analysis.

We took all the roadways above or below the ground level from DCP LION data and excluded the bike paths as well as pedestrian overpasses.

> Note: This dataset is manually created using [geojson.io](geojson.io), you can download the gist [here](https://gist.github.com/SPTKL/afdb70a12094aafbbb0b9ac7eff3811f)

## DDL
```sql
CREATE TABLE atypical_roadways.latest (
    streetname text,
    segmentid text,
    streetwidth_min text,
    streetwidth_max text,
    right_zipcode text,
    left_zipcode text,
    borocode integer,
    nodelevelf text,
    nodelevelt text,
    featuretyp text,
    trafdir text,
    number_total_lanes text,
    bikelane text,
    geom geometry(LineString,4326)
);
```
## About
`atypical_roadways` is generated using `dcp_lion.latest` and it is created using the following query: 
```sql
SELECT 
        street AS streetname, 
        segmentid, 
        streetwidth_min,
        streetwidth_max, 
        lzip AS left_zipcode, 
        rzip AS right_zipcode,
        LEFT(StreetCode, 1) AS borocode, 
        nodelevelf, 
        nodelevelt,
        featuretyp, 
        trafdir, 
        nullif(number_total_lanes, '  ')::NUMERIC AS number_total_lanes, 
        trim(bikelane) AS bikelane, 
        wkb_geometry AS geom
    FROM dcp_lion.latest
    WHERE ((nodelevelf!= 'M' AND nodelevelf!= '*' AND nodelevelf!= '$')
    OR (nodelevelt!= 'M' AND nodelevelt!= '*' AND nodelevelt!= '$'))
    AND trafdir != 'P'
    AND featuretyp != '1'
    AND (nullif(number_total_lanes, '  ')::NUMERIC != 1
    OR nullif(number_total_lanes, '  ')::NUMERIC IS NULL)
    AND trim(bikelane) != '1'
    AND trim(bikelane) != '2'
    AND trim(bikelane) != '4'
    AND trim(bikelane) != '9'
```