# How to detect Hashtags and Mentions in a string

### The magic Regular Expression 

The easiest way to do that is using an `NSRegularExpression`. The trick is to use the right RegExp for that.

* For Hashtags (`#hashtag`), the regular expression to use is `\B#\w+`
* For Twitter mentions (`@mention`), the regular expression is pretty similar: `\B@\w+`

This RegExp detects a `#` (for hashtag) or a `@` (for mention) that is at a word boundary `\B` (so not in the middle of a word, to avoid detecting for example email addresses `foo@bar.com` as a `@bar` mention), followed by one or more word-character (alphanumeric character, dash, etc) `\w`.

> Note: Remember to double-escape backslashes when using strings as a quoted literals in your source code, so one should actually use `@"\\B#\\w+"` in your source code for the `NSString` literal.

Once you have built the RegExp, the rest is pretty straightforward as you can stuff like enumerate all matches in a given string and do whatever you want with each match, like changing its font color, adding a link to that range of text, etc.

### Complete example:

```objc
NSMutableAttributedString* attrStr = …;

NSString* pattern = @"\\B#\\w+";
NSRegularExpression* hashTagRegExp = [NSRegularExpression regularExpressionWithPattern:pattern options:0 error:nil];
NSString* str = attrStr.string; // The plain text we will iterate over

[hashTagRegExp enumerateMatchesInString:str options:0 range:NSMakeRange(0,str.length)
                             usingBlock:^(NSTextCheckingResult *match, NSMatchingFlags flags, BOOL *stop)
{
    // For each "#xxx" hashtag found, add a custom link:
    NSString* tag = [[str substringWithRange:match.range] substringFromIndex:1]; // get the tag without the "#"
    NSString* linkURLString = [NSString stringWithFormat:@"tag:%@", tag]; // build a "tag:xxx" link
    [attrStr setLink:[NSURL URLWithString:linkURLString] range:match.range]; // add the URL
    // also, color it blue
    [attrStr setTextColor:[UIColor blueColor] range:match.range];
}];

// Once there, attester will have its hashtags colored in blue and "tag:xxx" URLs associated with them
// so you can use that later to detect which tag has been tapped using `-[NSURL host]` to extract that `xxx` part
```