## Classification of Tests:
* Unit test: is the method fulfilling its contract?
* Small integration test: Can two classes interact with each other?
* Medium integration test: Is a class interacting properly with all its dependencies? Does it anticipate and handle errors correctly? Are the needed functions exposed on an API/GUI?
* Sub-system test: Can two sub-systems interact with each other? Does one of them anticipate all errors of the other and does it deal with them appropriately?
* System test: Does the entire system behave as expected?

## Unit / Functional Testing Terminology:
* Test Double is a generic term for any test object that replaces a production object.
* Dummy objects are passed around but not actually used. They are usually fillers for parameter lists.
* Fakes have working implementations, but take some shortcut (e.g., InMemoryDatabase).
* Stubs provide canned answers to calls made during a test.
* Mocks have expectations which form a specification of the calls they do and do not receive.
* Test Driver is similar to a Mock, but calls the module/component under test instead of being called.


## Performance Testing:

Performance testing involves determining the following product / system characteristics:

* Speed - does the system respond quickly enough
* Capacity - is the infrastructure sized adequately
* Scalability - can the system grow to handle future volumes
* Stability - does the system behave correctly under load

## Test Coverage

* Every "if" has an "else" code path that needs to be tested, some else statements happens to be invisible.
