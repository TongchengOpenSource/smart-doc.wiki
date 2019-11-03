If you don't want to use smart-doc's current default API document template, then you can use smart-doc's open data interface to get the data of the rendered document to customize your own API documentation. Get the document data configuration as follows:

```
@Test
Public void testBuilderControllersApi() {
     // ApiConfig detailed configuration reference other documents
    ApiConfig config = new ApiConfig();
     // Get the data to the rendering API document
    List<ApiDoc> docList = ApiDocBuilder.listOfApiData(config);
}
```