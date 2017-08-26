## Front-end
Dependency injection and creating the application in a modular manner are two key principles used in the front-end to make unit testing easier. The Angular framework has been used to inject services into components, meaning that when unit testing Angular Components, interaction with the database, web APIs, and device storage can be easily 'mocked out' with a fake implementation so these sorts of external factors do not affect the test.

The services have been written in a way that they can be tested independently, which is particularly important in the case of the localDatabaseService which relies heavily on string SQL that should be thoroughly tested. The localDatabaseService allows the name of the database it interacts with to be modified, which means that tests can use a different database name to the one used by the application, so tests will not affect the running of the app on the device, and vice-versa.

By decoupling the presentation (Views) from the application and model logic (Component TypeScript and Models) using the Angular framework and data binding, logic in the Components and Models can be easily tested without worrying about View logic getting in the way.

## Back-end
Dependency Injection has also been used in the back-end ASP.Net project using the Unity library. By using Entity Framework to connect to the database, and injecting the DBContext into Controllers, the reliance on the database can be easily mocked out in tests with a fake Context.