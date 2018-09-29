**1998年10月DOM1级规范成为W3C推荐的标准，为基本的文档结构及查询提供了接口。**
*IE中所有DOM对象都是以COM对象的形式实现的。这意味着IE中的DOM对象与原生JavaScript对象行为或活动特点并不一致。*

## 节点层次
- 文档元素：文档的最外层元素，文档中的其他所有元素都包含在文档元素中。***每个文档只能有一个文档元素***
### Node类型
- `Node.ELMENT_NODE(1)`
- `Node.ATTRIBUTE_NODE(2)`
- `Node.TEXT_NODE(3)`
- `Node.CDATA_SECTION_NODE(4)`
- `Node.ENTITY_REFERENCE_NODE(5)`
- `Node.ENTITY_NODE(6)`
- `Node.PROCESSING_INSTRUCTION_NODE(7)`
- `Node.COMMENT_NODE(8)`
- `Node.DOCUMENT_NODE(9)`
- `Node.DOCUMENT_TYPE_NODE(10)`
- `Node.DOCUMENT_FRAGMENT_NODE(11)`
- `Node.NOTATION_NODE(12)`
通过`nodeType`能够确定节点的类型，为了兼容IE浏览器，需要
```
if (someNode.nodeType === 1) {   // someNode == Node.ELEMENT_NODE  在IE中无效
  alert('Node is an element.')
}
```
***并不是所有节点都受到web浏览器的支持***。
+ **nodeName**和**nodeType**属性
这两个属性完全取决于节点的类型。
```
**if (someNode.nodeType == 1) {**
  value = someNode.nodeName;
}
```
对于元素节点，nodeName中保存的始终都是元素的标签名，而nodeValue的值始终是null。
+ **节点关系**
文档中的节点关系就是一个家族谱。
 - `childNodes`: 保存着一个`NodeList`伪数组对象。是基于DOM结构动态执行查询的结果，DOM结构的变化能够自动反映在`NodeList`对象中。
```
Array.prototype.slice.call(someNode.childNodes, 0); // 在IE8及以下是无效的，因为是用COM对象实现的，不能使用JavaScript，只能遍历
```
 - `parentNode`: 指向文档属性的父节点。
 - `previousSibling`和`nextSibling`: 分别访问同一列表中的兄弟节点。如果没有就返回null
 - `ownerDocument`: 指向整个文档的文档节点。表示任何节点都属于它所在的文档，任何两个节点都不能同时存在于两个或更多个文档中。
+ **操作节点**
 - `appendChild`:
 - `insertBefore`:
 - `replaceChild`:
 - `removeChild`:
 - `cloneChild`: