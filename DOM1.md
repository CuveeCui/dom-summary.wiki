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