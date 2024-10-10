# Unit Testing
Terminology: stubs, spies, mocks etc - see https://martinfowler.com/bliki/TestDouble.html
## Angular Unit Testing
See https://v17.angular.io/guide/testing

It uses Jasmine: https://jasmine.github.io/.

For doc on methods see https://jasmine.github.io/api/5.2/jasmine

See more on : 
[Unit Test Guide for Talent Catalog Admin Portal](https://docs.google.com/document/d/1G0jvkf6vhl8FY9UPv1qIlZ7Kz_COBYpe/edit?usp=sharing&ouid=103371042357070995237&rtpof=true&sd=true)
## Disabling tests

### Use xit() or xdescribe() to Skip Specific Tests (Default generated tests)
You can skip specific test cases or test suites by prefixing them with x:

* xit(): Skips a specific test.
* xdescribe(): Skips an entire suite of tests.


## Tests failing for strange reasons?
Mostly tests will fail because your logic has changed and a test does not get what it expects.

But sometimes a test will fail because you have added new dependencies to your component, or you are calling new methods that the test calls. 
Then you can get strange errors. Here are some examples and possible fixes:

### _"NullInjectorError: No provider for HttpClient!"_

You need to add an import into TestBed for something that your component depends on. For example, HttpClientTestingModule in this case.

`    await TestBed.configureTestingModule({
      declarations: [ ChatsWithPostsComponent, ChatsComponent, ViewChatPostsComponent, ViewPostComponent, CreateUpdatePostComponent ],
      imports: [HttpClientTestingModule...]
      })
`

### _"Error: NG0302: The pipe 'translate' could not be found"_
You need to add TranslateModule.forRoot({}) to your imports

### _"Fixing ERROR: ['NG0303: Can't bind to]"_
This can be fixed by:
Adding schemas: [ CUSTOM_ELEMENTS_SCHEMA ] to every component or module 
[More details](https://stackoverflow.com/questions/39428132/custom-elements-schema-added-to-ngmodule-schemas-still-showing-error)
### _"Null config"_
Some modules don't handle null configs. Then you need to pass them an empty config. For example, if your component uses Local Storage, you need to configure it in the TestBed imports with an empty config. 
For example add ```LocalStorageModule.forRoot({})``` to the TestBed configuration imports.

### _"TypeError: this.chatService.combineChatReadStatuses is not a function"_
You have added a new method to a mocked up object (ChatService in this example) which is called during the test.
You need to add the method to the mocked up methods.

For example:

`
chatService = jasmine.createSpyObj('ChatService', ['combineChatReadStatuses',...])
`

## Testing components
https://v17.angular.io/guide/testing-components-basics

and

https://v17.angular.io/guide/testing-components-scenarios

For most of our components (which use services) look at https://v17.angular.io/guide/testing-components-scenarios#component-with-a-dependency

## HTTP Testing
See https://v17.angular.io/guide/http-test-requests

### Testing Services
See https://v17.angular.io/guide/testing-services

## Spring Unit Testing
???