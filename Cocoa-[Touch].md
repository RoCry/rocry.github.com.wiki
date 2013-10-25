## Cocoapods

```
# ignore all warnings from all pods
inhibit_all_warnings!

# ignore warnings from a specific pod
pod 'Facebook-iOS-SDK', :inhibit_warnings => true
```

## NSURL
```
NSURL *baseURL = [NSURL URLWithString:@"http://example.com/v1/"] // http://example.com/v1/;
[NSURL URLWithString:@"foo" relativeToURL:baseURL];                     // http://example.com/v1/foo
[NSURL URLWithString:@"foo?bar=baz" relativeToURL:baseURL];             // http://example.com/v1/foo?bar=baz
[NSURL URLWithString:@"/foo" relativeToURL:baseURL];                    // http://example.com/foo
[NSURL URLWithString:@"foo/" relativeToURL:baseURL];                    // http://example.com/v1/foo
[NSURL URLWithString:@"/foo/" relativeToURL:baseURL];                   // http://example.com/foo/
[NSURL URLWithString:@"http://example2.com/" relativeToURL:baseURL];    // http://example2.com/
```

## Xcode
http://stackoverflow.com/questions/6910901/canonical-list-of-xcode-environment-variables