**Question:** So one thing I want to do is write up some expectations that document and test the attributes my object will have. I have a pattern like below but it's not as DRY as I'd like. Could someone point me in the right direction as to how I might DRY this up or utilize the message related expectations to simplify these?

```
   it(@"has an assignable NSString attribute for name", ^{
        NSString *newStringValue = @"Some cool string.";
        company.name = newStringValue;
        [ [company.name should] equal:newStringValue];
    });
    
    it(@"has an assignable NSString attribute for note", ^{
        NSString *newStringValue = @"Some cool string.";
        company.note = newStringValue;
        [ [company.note should] equal:newStringValue];
    });
```