| GPQ rule | OGC rule | OGC Text |
|----------|----------|----------|
|  ✓ geometry columns must be stored using the BYTE_ARRAY parquet type | [requirement 1](https://github.com/opengeospatial/geoparquet/blob/ogc-template/format-specs/requirements/requirement001.adoc) part 1| Geometry columns SHALL be stored using the BYTE_ARRAY parquet type. | 
| none | [requirement 1](https://github.com/opengeospatial/geoparquet/blob/ogc-template/format-specs/requirements/requirement001.adoc) part 2 | Geometries SHALL be encoded as [Well Known Binary (WKB)](https://en.wikipedia.org/wiki/Well-known_text_representation_of_geometry#Well-known_binary). |
| none | [requirement 2](https://github.com/opengeospatial/geoparquet/blob/ogc-template/format-specs/requirements/requirement002.adoc) part 1 | Geometry columns SHALL be at the root of the schema. |
|  ✓ geometry columns must not be grouped | [requirement 2](https://github.com/opengeospatial/geoparquet/blob/ogc-template/format-specs/requirements/requirement002.adoc) part 2 | A geometry SHALL NOT be a group field or nested in a group. |
|  ✓ geometry columns must be required or optional, not repeated | [requirement 3](https://github.com/opengeospatial/geoparquet/blob/ogc-template/format-specs/requirements/requirement003.adoc) part 1 | The repetition for all geometry columns SHALL be “required” (exactly one) or “optional” (zero or one). |
|  ✓ geometry columns must be required or optional, not repeated | [requirement 3](https://github.com/opengeospatial/geoparquet/blob/ogc-template/format-specs/requirements/requirement003.adoc) part 2 | A geometry column SHALL NOT be repeated. |
| ✓ file must include a "geo" metadata key | [requirement 4](https://github.com/opengeospatial/geoparquet/blob/ogc-template/format-specs/requirements/requirement004.adoc) part 1 | A GeoParquet file SHALL include a geo key in the Parquet metadata (see FileMetaData::key_value_metadata). |
|  ✓ metadata must be a JSON object| [requirement 4](https://github.com/opengeospatial/geoparquet/blob/ogc-template/format-specs/requirements/requirement004.adoc) part 2 | The value of this key SHALL be a JSON-encoded UTF-8 string representing the file and column metadata that validates against the GeoParquet metadata schema. |
|   ✓ metadata must include a "columns" object | [requirement 4](https://github.com/opengeospatial/geoparquet/blob/ogc-template/format-specs/requirements/requirement004.adoc) part 3 | Each geometry column in the dataset SHALL be included in the columns field (specified in [[tbl_file_and_column_metadata_fields]](https://github.com/opengeospatial/geoparquet/blob/ogc-template/format-specs/requirements/requirement004.adoc#tbl_file_and_column_metadata_fields)) with the following content (specified in [[tbl_column_metadata]](https://github.com/opengeospatial/geoparquet/blob/ogc-template/format-specs/requirements/requirement004.adoc#tbl_column_metadata)), keyed by the column name |
|  ✓ optional "crs" must be null or a PROJJSON object | [requirement 5](https://github.com/opengeospatial/geoparquet/blob/ogc-template/format-specs/requirements/requirement005.adoc) part 1 | If CRS is provided, the CRS SHALL be provided in [PROJJSON](https://proj.org/specifications/projjson.html) format. |
|  none | [requirement 5](https://github.com/opengeospatial/geoparquet/blob/ogc-template/format-specs/requirements/requirement005.adoc) part 2 | If CRS is not provided, all coordinates in the geometries MUST use longitude, latitude based on the WGS84 datum, and the default value is [OGC:CRS84](https://www.opengis.net/def/crs/OGC/1.3/CRS84) for CRS-aware implementations. |
|  none | [requirement 6](https://github.com/opengeospatial/geoparquet/blob/ogc-template/format-specs/requirements/requirement006.adoc) part 1 | If the crs field defines a dynamic CRS, the coordinates SHALL always be qualified with the epoch at which they are valid. |
| ✓ optional "epoch" must be a number | none (though the above is related) | none |






 ✓ metadata must include a "version" string
 ✓ metadata must include a "primary_column" string

 ✓ column metadata must include the "primary_column" name
 ✓ column metadata must include a valid "encoding" string
 ✓ column metadata must include a "geometry_types" list
 ✓ optional "orientation" must be a valid string
 ✓ optional "edges" must be a valid string
 ✓ optional "bbox" must be an array of 4 or 6 numbers

 ✓ all geometry values match the "encoding" metadata
 ✓ all geometry types must be included in the "geometry_types" metadata (if not empty)
 ✓ all polygon geometries must follow the "orientation" metadata (if present)
 ✓ all geometries must fall within the "bbox" metadata (if present)

