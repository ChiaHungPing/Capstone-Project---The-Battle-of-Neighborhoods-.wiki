# Welcome to the Capstone-Project---The-Battle-of-Neighborhoods- wiki!

## Analysis on Toronto Neighborhoods 

### Discussion of the Background 

The aim of the report is aimed to help both home buyers and investors whether be in local or foreign to identify the neighborhoods that are either at the center or outer border of Toronto city. The characteristic for clustering is based upon the frequency occurrence of five retail store types that are interested in for analysis, which are shopping mall, supermarket, plaza, department store, and big box store. Neighborhoods will be clustered using K-Nearest Neighbors algorithm into three clusters, which are cluster located in the city center, middle of center and outer border city, and outer border Toronto city. With the help of this report, home buyers and investors are able to identify which neighborhood is located in the center, between center and outer border, or outer border of Toronto city. 


### Description of the data 

The data will be derived from two major sources: 

The list of neighborhoods from Wikipedia. Postal code and borough in which the neighborhoods belongs in for each neighborhood. The dataset will then merge with the readily available Geocode package. Together the dataset will have five columns, which are Neighborhood, Postal Code, Borough, Latitude, and Longitude. 

The other piece of information that we are needed is the retail stores that are mentioned above, which are shopping mall, supermarket, plaza, department store, and big box store located within the neighborhood will be derived from Foursquare via API call. The dataset will consist of information regarding the coordinate and type of each retail stores.

The two datasets will then merge together for analysis. 
