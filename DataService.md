Taking the advantages of Typescript I created a DataService that implements IDataService interface located in the DataServiceInterfaces.ts file to have all methods related with the API. 

The idea is have the option to work with a mock service to avoid interact with the final API. In my case I use for mock AI json-server. In this case this option is pending to implement.

The DataService class use a model defined in the model folder. 

![Model and Service folder](https://user-images.githubusercontent.com/35887433/74609317-557bcc00-50e9-11ea-982b-3800cdca720d.PNG)