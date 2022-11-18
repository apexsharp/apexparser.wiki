Apex ←→ C# - Two Way [Transpiler](https://en.wikipedia.org/wiki/Source-to-source_compiler).

<span style="color:green;font-weight:700;font-size:20px">
    markdown color font styles
</span>

ApexSharp.ApexParser

var ast = ApexSharpParser.GetApexAst(string apexCode) var apexCode = ApexSharpParser.GetApex(ast)

ApexSharp.ApexToCSharp

ApexToCSharp.convertToCSharp(apexparser ast)

CSharpToApex

SyntaxTree tree = CSharpSyntaxTree.ParseText(cSharpFile); var root = (CompilationUnitSyntax)tree.GetRoot(); var ast CSharpToApex.ConvertToApexAst(root)

TApexSharp.CSharpToApex

Var apexCode = ApexSharpParser.GetApex(ast)

This is very early stage Beta Software use it at your own risk :-).

Jay EMail: [Jay@JayOnSoftware.com](mailto:Jay@JayOnSoftware.com) [LinkedIn](https://www.linkedin.com/in/jayonsoftware/)
