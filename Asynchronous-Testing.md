Kiwi supports asynchronous testing. This allows conducting integration tests - testing multiple objects collaborating together - as well as unit tests, given that it's very common for iOS applications to have components that collaborate with the main thread via background threads. 

An example: 

```objective-c
    context(@"Fetching service data", ^{
        it(@"should receive data within one second", ^{

            [[LRResty client] get:@"http://www.example.com" withBlock:^(LRRestyResponse* r) {
                NSLog(@"That's it! %@", [r asString]);
                fetchedData = [r asString];
            }];

            [[expectFutureValue(fetchedData) shouldEventually] beNonNil];


        });

    });
```

