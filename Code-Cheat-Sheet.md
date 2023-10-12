* Get the full name of the Symbol:
[ISymbol].ToDisplayString(SymbolDisplayFormat.FullyQualifiedFormat)
* Get the Symbol that contains the given Symbol (for examble get the class symbol of a field symbol):
[ISymbol].ContainingSymbol