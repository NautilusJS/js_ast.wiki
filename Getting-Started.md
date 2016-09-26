## Parsing a source file
First, you get a parser with:

    JSParser parser = new JSParser();
If you want to restrict what can be validly parsed, you can specify a dialect:

    JSParser es5Parser = new JSParser(JSStandardDialect.ES5);