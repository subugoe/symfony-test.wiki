This project can be seen as a proposal for a web architecture that can be tested easily. The main functionality can be isolated and tested with a unit testing tool. This is hard to achieve if you use a web framework and follow the implementation instructions given by the people who made that framework. The proposed architecture contains models, views, and controllers. However, it is not a classic MVC architecture, but is rather based on the principles described by "Uncle Bob" in his book "Clean Architecture".

The following pictures explain step-by-step the architecture that is implemented in this project. The web framework Symfony and the programming language PHP are used. However, the usage is only exemplary, i. e., the same architecture can be built with every other language and framework.

## Part 1

[[images/presentation-and-dataaccess.png]]

In the above picture, you can see the two "dumb" layers. The presentation layer contains views (defined in HTML and CSS), but also the whole Symfony framework with its controllers, templates, and other things. Ideally, this layer should not contain any complex logic, which means as few if-statements as possible. The reason is that the code in this layer will not be unit-tested, because the framework does not allow clean isolation of code. For example, you cannot test a Symfony controller by itself, because it derives from a special class that must be initialized by the framework. So, if there are no if-statements, then in theory only one integration test (involving several layers) will cover all the corresponding code in the presentation layer. 

The same is true for the data access layer. This layer should be as "thin" as possible, that is, it should get the data and just return it unprocessed (e. g. as strings) to the higher layer.

Note that the presentation layer is here the "decision maker". Symfony is the bootstrapping process and it sets the implementation of the data access into a global variable. This has a couple of advantages. First, the data access layer becomes replaceable. Here, we use a Solr implementation, but we can implement a MySQL, MongoDB, or whatever class, and easily choose that one from the presentation. Second, it makes unit testing possible, as we will see later.

To see this first part of the architecture in action, take a look at the files:

* [```lemma.html.twig```](https://github.com/subugoe/symfony-test/blob/master/templates/article/lemma.html.twig), [```LemmaController.php```](https://github.com/subugoe/symfony-test/blob/master/src/Controller/LemmaController.php): No if-statements.

* [```SolrGateway.php```](https://github.com/subugoe/symfony-test/blob/master/src/DataAccess/Gateway/SolrGateway.php): Uses Solarium, also no if-statements.

* [```Kernel.php```](https://github.com/subugoe/symfony-test/blob/master/src/Kernel.php#L39): Sets the global 'gateway' variable in configureCustomContext().

## Part 2

[[images/presentation-calls-businesslogic.png]]

The new thing here is the "Business logic" layer in the middle. This should be our actual program containing functionality like data validation, error handling, logging, data filtering, sorting, conversions, and so on.
This functionality is derived from the use cases of the project. We can have several 'Usecase' classes which can be directly accessed by the presentation layer. This means that these classes form the public API of the business logic layer. All the classes here must not contain any knowledge of Symfony, nor of Solarium. Ideally, they are simple PHP classes without any dependencies to frameworks or the network. This way, they all can be unit tested in isolation. Also, the fact that the business logic has a clear API makes it possible for us to switch the complete presentation layer and replace it for example with a REST interface or even with a simple command-line tool.

You can see a real-life example in the file [```LemmaUsecase.php```](https://github.com/subugoe/symfony-test/blob/master/src/BusinessLogic/Usecase/LemmaUsecase.php). Its public function ```constructItem()``` is the actual logic of our program. Note that the [```LemmaController```](https://github.com/subugoe/symfony-test/blob/master/src/Controller/LemmaController.php) class only knows about this function and just passes its results to the Twig view.

## Part 3

[[images/dataaccess-implements-interface.png]]

The only difference in this image is the relationship between the data access layer and the business logic layer.
Our business logic never uses the data access class directly, but rather always through an interface. This interface is part of the business logic layer. The data access class implements the interface.

The important thing to recognize here is that the two "dumb" layers have a dependency on the business logic, as indicated by the inward directions of the two arrows. In contrast, the business logic does not depend neither on the presentation, nor on the data access. This is crucial for the business logic to be unit testable, but as a side effect makes the whole architecture very flexible and decoupled.

To understand how the access through the interface is implemented, take a look at the constructor of the class [```LemmaUsecase```](https://github.com/subugoe/symfony-test/blob/master/src/BusinessLogic/Usecase/LemmaUsecase.php). The class uses the global data access variable which was set at the start-up by the presentation layer. The interface itself is of the generic type [```BackendGateway```](https://github.com/subugoe/symfony-test/blob/master/src/BusinessLogic/Gateway/BackendGateway.php), so the business logic doesn't care if it deals with a Solr implementation, a MySQL implementation, or a Mock object used in a test.

## Part 4

[[images/complete-architecture.png]]

The last piece of the architecture are the data structures that are passed between the three layers. Again, we don't want to have external dependencies going out from the business logic layer, so those data structures are defined in that layer.

The data access layer produces 'model' objects and passes them to the business logic. These objects contain all the unprocessed data returned from Solr. We don't want to use Solarium-specific objects here, because we want to keep the data access layer generic and the business logic layer unit-testable. The business logic then validates and processes these objects and creates another kind of objects, 'view model' objects. These contain processed data that is specifically adapted and ready-to-use for the presentation layer. Ideally, the presentation doesn't have to do anything but to show the data "as-is".

In the project, you can see concrete examples of model classes in [```Item.php```](https://github.com/subugoe/symfony-test/blob/master/src/BusinessLogic/Model/Item.php) and [```Reference.php```](https://github.com/subugoe/symfony-test/blob/master/src/BusinessLogic/Model/Reference.php). These are simple data structures containing only public properties that correspond to Solr fields. The business logic needs several of them to produce one view model object ([```ViewItem.php```](https://github.com/subugoe/symfony-test/blob/master/src/BusinessLogic/ViewModel/ViewItem.php)). The business logic also adds some 'visibility' properties that can be used by the presentation to show or hide the actual element (e. g. by setting ```class="visible"``` or ```class="invisible"```). Again, this way the presentation doesn't have to use any if-statements.

## Replacing the presentation

[[images/command-line.png]]

As stated above, it is very easy to replace the complete presentation layer. The example in this project is a command-line tool. Take a look at the file [```LemmaGetter.php```](https://github.com/subugoe/symfony-test/blob/master/src/Command/LemmaGetter.php). Just like the Symfony-based presentation, it sets the Solr data access as a global variable and uses the API of the business logic. The two other layers act in exactly the same way and don't have to be changed at all.

## Unit testing

[[images/unit-testing.png]]

With this flexible architecture in place, we now can isolate the business logic by replacing both the presentation layer and the data access layer inside of a test class. The unit test now takes the role of the presentation and sets a mock object instead of the Solr access. The mock object only returns prepared values, i. e. doesn't use any connections to Solr.

As an example, you can look at the file [```LemmaUsecaseTest.php```](https://github.com/subugoe/symfony-test/blob/master/tests/Usecase/LemmaUsecaseTest.php). The most complicated part is the creation of a mock object with the help of the class [```MockCreator```](https://github.com/subugoe/symfony-test/blob/master/tests/Mock/MockCreator.php), which also sets the mock as a global variable. The rest is just calling the business logic and inspecting the returns or checking for expected exceptions.

## Integration testing

[[images/integration-testing.png]]

Integration testing looks similar to unit testing. The big difference is that the presentation layer is also tested and not replaced. In Symfony, this kind of tests are called "web tests". As you can see in the image, the web test is again part of the presentation layer and it sets the global data access variable. Next, the test executes a controller, which is our own implementation and which is bound to the Symfony framework. From here on, the controller, the business logic, and the Twig templating are executed exactly as in the real environment. In the end, the web test gets the HTML page and can check it for correctness. All of this works without the need of an HTTP server, because the Symfony people implemented the ```WebTestCase``` which handles all the Symfony initialization stuff.

One point to note here is that integration tests are in general much slower than unit tests. They are also more complex, but still must be adapted more frequently, because the presentation is likely to change dramatically even in the last days of the project (or even after launching). This is why you should have as few integration tests as possible, maybe a dozen or two. This is the main reason why the presentation layer should be "dumb" by not having if-statements. One complete HTML page can then be tested by just one or a few web tests. In contrast, the number of unit tests can be as high as several hundreds or in large projects even thousands.

To get a concrete idea of this, you can take a look at [```LemmaControllerTest.php```](https://github.com/subugoe/symfony-test/blob/master/tests/Controller/LemmaControllerTest.php). There, you can see that the [```FakeGateway```](https://github.com/subugoe/symfony-test/blob/master/tests/Fakes/FakeGateway.php) is set as the data access global variable. It is just a class that returns hard-coded values instead of asking Solr. It is a less dynamic, but a much simpler solution than the one with the mocks in the unit testing section above. We can just as well use mocks if we need more flexibility. 

A further step, which is not handled here, could be to use the real data access layer with a Solr server containing some test data. That kind of integration tests would test all of our layers. However, it would be very slow because of the network access and for that reason you should only implement a couple of those. If your data access layer is "dumb" enough, then you probably won't need this kind of testing.