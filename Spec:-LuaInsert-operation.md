```xml
<LuaInsert>
	<SourceFile>ommeldata/inject/director_init.lua</SourceFile>
	<TargetFile>data/scripts/director_init.lua</TargetFile>
	<Where>
		<!-- AST search... -->
	</Where>
</LuaInsert>
```

* `SourceFile` - string - path to the mod file being copied
* `TargetFile` - string (optional) - the path to copy to, if not present, the appropriate game path equivalent to `SourceFile` will be used (e.g. `ommeldata/scripts/director_init.lua` -> `data/scripts/director_init.lua`)
* `Where` - AST search - the search query (see below)

### AST

LuaInsert is not just a rudimentary function that inserts text on a particular line or offset (like TextInsert) - instead, it will actually parse the target script and give you a powerful ability to search within a runtime object representation of the source code. This means that multiple mods can attempt to insert scripts at certain positions (say, before a `print` call with the argument `"abc"`) and they will work properly and in the correct order.

However, due to this power, LuaInsert is the most complex operation, featuring 20 something datatypes to use in the search (`Where`) element. To start off, the `Where` element is an element of type `Block`.

### Block (*Statement*)
```xml
<Block full="0">
	<Statements>
		<!-- list of Statement objects -->
	</Statements>
</Block>
```

* `full` - boolean - if `1`, the block must match 1:1 (that is, all the statements must be specified at the exact same indexes)

### Assignment (*Statement*)

```xml
<Assignment>
	<Variables>
		<!-- list of Assignable objects -->
	</Variables>
	<Expressions>
		<!-- list of Expression objects -->
	</Expressions>
</Assignment>
```

### BinaryExpression (*Expression*)
```xml
<BinaryExpression operation="...">
	<Left>
		<!-- Expression object -->
	</Left>
	<Right>
		<!-- Expression object -->
	</Right>
</BinaryExpression>
```

Possible values for `operation` (case insensitive):
* Addition
* Subtraction
* Multiplication
* Division
* Power
* Modulo
* Concat
* GreaterThan
* GreaterOrEqual
* LessThan
* LessOrEqual
* Equal
* Different
* And
* Or

### BoolLiteral (*Expression*)
```xml
<BoolLiteral value="..." />
```

* `value` - boolean (`0` or `1`)

### BreakStatement (*Statement*)
```xml
<BreakStatement />
```

### FunctionCall (*Statement*, *Expression*)
```xml
<FunctionCall>
	<Function>
		<!-- Expression object -->
	</Function>
	<Arguments>
		<!-- List of Expression objects -->
	</Arguments>
</FunctionCall>
```

### FunctionDefinition (*Statement*, *Expression*)
```xml
<FunctionDefinition>
	<Arguments>
		<!-- List of Argument utility objects, examples: -->
		<Argument value="a" />
		<Argument value="b" />
	</Arguments>
	<Body>
		<!-- Block object -->
	</Body>
</FunctionDefinition>
```

### GenericFor (*Statement*)
```xml
<GenericFor>
	<Variables>
		<!-- List of Variable utility objects, examples: -->
		<Variable value="a" />
		<Variable value="b" />
	</Variables>
	<Expressions>
		<!-- List of Expression objects -->
	</Expressions>
	<Block>
		<!-- Block object -->
	</Block>
</GenericFor>
```

### IfStatement (*Statement*)
```xml
<IfStatement>
	<Condition>
		<!-- Expression object -->
	</Condition>
	<Block>
		<!-- Block object -->
	</Block>
	<ElseIfs>
		<!-- List of IfStatement objects -->
	</ElseIfs>
	<Else>
		<!-- Block object -->
	</Else>
</IfStatement>
```

### LocalAssignment (*Statement*)
```xml
<LocalAssignment>
	<Names>
		<!-- List of Name utility objects, examples: -->
		<Name value="a" />
		<Name value="b" />
	</Names>
	<Expressions>
		<!-- List of Expression objects -->
	</Expressions>
</LocalAssignment>
```

### NilLiteral (*Expression*)
```xml
<NilLiteral />
```

### NumberLiteral (*Expression*)
```xml
<NumberLiteral value="..." />
```
* `value` - double

### NumericFor (*Statement*)
```xml
<NumericFor>
	<Var>
		<!-- Expression object -->
	</Var>
	<Limit>
		<!-- Expression object -->
	</Limit>
	<Step>
		<!-- Expression object -->
	</Step>
	<Variable>
		<!-- String -->
	</Variable>
	<Block>
		<!-- Block object -->
	</Block>
</NumericFor>
```

### RepeatStatement (*Statement*)
```xml
<RepeatStatement>
	<Condition>
		<!-- Expression object -->
	</Condition>
	<Block>
		<!-- Block object -->
	</Block>
</RepeatStatement>
```

### ReturnStatement (*Statement*)
```xml
<ReturnStatement>
	<Expressions>
		<!-- List of Expression objects -->
	</Expressions>
</ReturnStatement>
```

### StringLiteral (*Expression*)
```xml
<StringLiteral value="..." />
```
* `value` - string

### TableAccess (*Expression*, *Assignable*)
```xml
<TableAccess>
	<Table>
		<!-- Expression object -->
	</Table>
	<Index>
		<!-- Expression object -->
	</Index>
</TableAccess>
```

### TableConstructor (*Expression*)
```xml
<TableConstructor>
	<Values>
		<!-- List of Entry utility objects, example: -->
		<Entry>
			<Key>
				<!-- Expression object -->
			</Key>
			<Value>
				<!-- Expression object -->
			</Value>
		</Entry>
	</Values>
</TableConstructor>
```

### UnaryExpression (*Expression*)
```xml
<UnaryExpression operation="...">
	<Expression>
		<!-- Expression object -->
	</Expression>
</UnaryExpression>
```
Possible values for `operation` (case insensitive):
* Negate
* Invert
* Length

### VarargsLiteral (*Expression*)
```xml
<VarargsLiteral />
```

### Variable (*Expression*, *Assignable*)
```xml
<Variable name="...">
	<Prefix>
		<!-- Expression object -->
	</Prefix>
</Variable>
```
* `name` - string

### WhileStatement (*Statement*)
```xml
<WhileStatement>
	<Condition>
		<!-- Expression object -->
	</Condition>
	<Block>
		<!-- Block object -->
	</Block>
</WhileStatement>