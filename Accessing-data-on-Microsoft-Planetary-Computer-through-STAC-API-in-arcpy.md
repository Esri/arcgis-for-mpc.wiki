Data on Microsoft Planetary Computer can be accessed through STAC API in arcpy by constructing a search query and using the query in `arcpy.ia.RasterCollection.fromSTACAPI` to create a [RasterCollection](https://pro.arcgis.com/en/pro-app/latest/arcpy/image-analyst/rastercollection-class.htm) object.
<br>
_Example (creating a RasterCollection of [NAIP](https://planetarycomputer.microsoft.com/dataset/naip) images for the state of California in 2020):_
<br>
`query = {
    "collections": ["naip"],
    "query": {"naip:state": {"eq": 'ca'}},
    "datetime": "2020-01-01/2020-12-31",
    "limit": 1000
          }`
<br>
`rc = arcpy.ia.RasterCollection.fromSTACAPI(stac_api="https://planetarycomputer.microsoft.com/api/stac/v1",
                                  query=query,
                                  attribute_dict={
                                      "Name":"id",
                                      "StdTime":"datetime",
                                      "Spatial Reference":"proj:epsg",
                                      "Extent": "bbox"
                                    })`

Details on how to construct a search query can be found [here](https://github.com/stac-api-extensions/collection-search)

If you know the item url of a raster, you can also use `arcpy.Raster.fromSTACItem` to create a [Raster](https://pro.arcgis.com/en/pro-app/latest/arcpy/classes/raster-object.htm) object.
<br>
_Example (creating a Raster of a single [NAIP](https://planetarycomputer.microsoft.com/dataset/naip) image):_
<br>
`raster = Raster.fromSTACItem(stac_item="https://planetarycomputer.microsoft.com/api/stac/v1/collections/naip/items/tx_m_2609719_se_14_060_20201217")`

If the collection requires a token to access (e.g. landsat-c2-l2), you need to create an [AIO](https://prodev.arcgis.com/en/pro-app/latest/arcpy/classes/aio-object.htm) object referencing the Cloud Storage Connection file located on `C:\AMPC_Resources\ACS_Files` before performing any search operation.
<br>
_Example:_
<br>
`from arcpy import AIO`
<br>
`a = AIO(r'C:\AMPC_Resources\ACS_Files\esrims_pc_landsat-c2-l2.acs')`

_Example (creating a [RasterCollection](https://pro.arcgis.com/en/pro-app/latest/arcpy/image-analyst/rastercollection-class.htm) of Landsat-9 images covering the big Island of Hawaii in 2022):_
<br>
`a = AIO(r'C:\AMPC_Resources\ACS_Files\esrims_pc_landsat-c2-l2.acs')`
<br>
`query = {
    "collections": ["landsat-c2-l2"],
    "bbox": [-156.1271927, 18.8710955, -154.7755921, 20.2990569],
    "query": {"platform": {"in": ["landsat-9"]}},
    "datetime": "2022-01-01/2022-12-31",
    "limit": 1000
          }`
<br>
`rc = arcpy.ia.RasterCollection.fromSTACAPI(stac_api="https://planetarycomputer.microsoft.com/api/stac/v1",
                                  query=query,
                                  attribute_dict={
                                      "Name":"id",
                                      "Cloud Cover":"eo:cloud_cover",
                                      "StdTime":"datetime",
                                      "Platform":"platform",
                                      "Spatial Reference":"proj:epsg",
                                      "Extent": "bbox"
                                    })`

A number of Python notebook workflows are also available under `C:\AMPC_Resources\Notebook_Examples`