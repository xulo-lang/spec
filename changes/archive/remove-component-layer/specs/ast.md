# AST Schema — Delta: Remove Component Nodes

> **Delta** — deletes the `### Component declarations` section,
> `ComponentExpr`, `ComponentBlockNode`, `ChildItemNode`, and
> `BindingExprNode`; narrows `ArgNode.value`; and updates the type-name prose,
> the expression-union list, the `CallExpr` note, and the statement union in
> `ast.md`.

## Component declarations

Delete the entire `### Component declarations` section, including the
`ComponentDeclaration` union and the `StateDeclaration`, `StoreDeclaration`,
`EffectDeclaration`, and `EnvironmentDeclaration` interfaces.

Delete `ComponentDeclaration` from `StatementNode`:

```typescript
type StatementNode =
  | FnDeclaration
  | LetDeclaration
  | ConstDeclaration
  | ReturnStatement
  | BreakStatement
  | ContinueStatement
  | DeferStatement
  | AssignmentNode
  | ExpressionStatement
  | ForStatement
  | WhileStatement;
```

## Expressions

Delete `ComponentExpr` from `ExpressionNode`; the union ends:

```typescript
  | SpawnExpr
  | LockExpr;
```

Delete the note that explains a component invocation with a children block.

## Types

Replace the `NamedType` example:

`NamedType` carries the `Path` of a named type, so `net::Client` keeps its
head and segments; `GenericType` adds the `TypeArgs` of an application to the
same path.

## Statements

The `Statement` production quoted in the AST becomes:

```text
Statement = ( FnDecl | LetDecl | ConstDecl | ReturnStmt | BreakStmt | ContinueStmt | DeferStmt | Assignment | ExpressionStatement | ForStmt | WhileStmt ) StatementEnd
```

## Common nodes

`BlockNode` is the body of a function, an `if`, a `for`, or a `while`; the
paragraph about a separate children block is deleted.

`ArgNode` becomes:

```typescript
interface ArgNode extends BaseNode {
  type: 'Arg';
  name: IdentifierNode | null;
  value: ExpressionNode;
}
```

Delete `ComponentBlockNode`, `ChildItemNode`, and `BindingExprNode`.

`PlaceNode` is an assignment target only:

`PlaceNode` mirrors `Place = Identifier | Place "." Identifier | Place "." IntegerLiteral | Place "[" Expression "]" | "(" Place ")"`; the parenthesized form adds no node (the inner place is used), and `IndexPlaceNode` carries a subscript. It is never a general expression; it is what an assignment target is made of.
