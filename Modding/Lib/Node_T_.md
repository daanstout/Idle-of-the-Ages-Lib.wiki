#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI.Parsing.Trees](IdleOfTheAgesLib.UI.Parsing.Trees 'IdleOfTheAgesLib.UI.Parsing.Trees')

## Node<T> Class

A node that contains information about a HTML tag for the UI.

```csharp
public abstract class Node<T>
    where T : IdleOfTheAgesLib.UI.Parsing.Trees.Node<T>
```
#### Type parameters

<a name='IdleOfTheAgesLib.UI.Parsing.Trees.Node_T_.T'></a>

`T`

The type of the node.

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Node<T>

Derived  
&#8627; [CssNode](CssNode 'IdleOfTheAgesLib.UI.Parsing.Trees.CssNode')  
&#8627; [HtmlNode](HtmlNode 'IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode')

| Constructors | |
| :--- | :--- |
| [Node()](Node_T_.Node() 'IdleOfTheAgesLib.UI.Parsing.Trees.Node<T>.Node()') | Initializes a new instance of the [Node&lt;T&gt;](Node_T_ 'IdleOfTheAgesLib.UI.Parsing.Trees.Node<T>') class. |

| Properties | |
| :--- | :--- |
| [ChildNodes](Node_T_.ChildNodes 'IdleOfTheAgesLib.UI.Parsing.Trees.Node<T>.ChildNodes') | Gets the child nodes of this node. |
| [Identifier](Node_T_.Identifier 'IdleOfTheAgesLib.UI.Parsing.Trees.Node<T>.Identifier') | Gets the HTML tag that this node is for. |
| [Parent](Node_T_.Parent 'IdleOfTheAgesLib.UI.Parsing.Trees.Node<T>.Parent') | Gets the parent node of this node. |

| Methods | |
| :--- | :--- |
| [AddChildNode(T)](Node_T_.AddChildNode(T) 'IdleOfTheAgesLib.UI.Parsing.Trees.Node<T>.AddChildNode(T)') | Adds a node as a child of this node. |
