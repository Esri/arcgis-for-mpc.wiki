Data on Microsoft Planetary Computer are stored on Azure Blob Storage containers and are cataloged using the [SpatioTemporal Asset Catalog (STAC)](https://stacspec.org/en) specifications. Microsoft provides [STAC API](https://planetarycomputer.microsoft.com/api/stac/v1/docs) endpoints for searching data sets by location, time and metadata. 

Starting in ArcGIS Pro 3.2, we have implemented STAC UI/UX that utilizes these APIs to search and discover data sets that lives within the Microsoft Planetary Computer as well as other STAC Catalogs. We have also provided [Cloud Storage Connection files (ACS)](https://pro.arcgis.com/en/pro-app/latest/help/projects/connect-to-cloud-stores.htm) to handle any authentication process required by [Microsoft](https://planetarycomputer.microsoft.com/docs/concepts/sas/) located in `C:\AMPC_Resources\ACS_Files`. 
<br>

**We also provide a pre-configured STAC connection file** `C:\AMPC_Resources\MPC_STAC_Connection.astac` **that allows you to start working with [supported collections](https://prodev.arcgis.com/en/pro-app/latest/help/data/imagery/supported-stac-collections.htm) directly.**

For instructions on how to create your own STAC connections, please refer to this [page](https://prodev.arcgis.com/en/pro-app/latest/help/data/imagery/introduction-to-stac.htm).

Only raster datasets are supported from STAC as of ArcGIS Pro 3.2.