# Documentation

## ImportAnnotations
 Annotations following the scheme `$$IMPORT( some-xpath )$$` where `some-xpath` denotes an XPath expression relative to the result(s) of `requestedElementLocation` may be used in various params of the following custom AuthorOperations.

## AuthorOperations
This software package consists of the following six operations. Please find notes on how to create your own custom action from one of these Java operations in the [official documentation of the Actions Subtab](https://www.oxygenxml.com/doc/versions/19.1/ug-editor/topics/the-actions-sub-tab.html).

### DisplayImportChartOperation
_org.adwmainz.da.extensions.importmore.operations.DisplayImportChartOperation_

This custom operation creates a dialog containing a pie chart that you can use to visualize how many elements from an external resource are also in the document currently opened in the Author Mode. It has the following arguments:

| Argument         | Description             |
|:-----------------|:------------------------|
| resourceLocation | The URL of the external resource containing the original elements. (You may use [AskMoreAnnotations](https://github.com/digicademy/AskMoreXtension/wiki#askmoreannotations) here.) |
| requestedElementLocation | An XPath expression identifying elements in the external resource that should be compared to the ones in the Document currently opened in the Author Mode. |
| namespacePrefixes | The namespace prefixes used in `requestedElementLocation`, separated by new lines. (This list must contain as many values as the following one!) |
| namespaceURIs | The namespace URIs used in `requestedElementLocation`, separated by new lines. (This list must contain as many values as the preceding one!) |
| localElementLocation | An XPath expression identifying elements in the Document currently opened in the Author Mode that should be compared to the ones from the external resource. |
| displayPercentages | Specifies whether percentages should be displayed on the chart or not. |
| presicion | The number of fraction digits that should be displayed if `displayPercentages` is set to `true`. |
| dialogTitle | The title of the generated dialog. (defaults to _Import stats_) |

### ImportAnnotatedFragmentOperation
_org.adwmainz.da.extensions.importmore.operations.ImportAnnotatedFragmentOperation_

Extends the **InsertOrReplaceAnnotatedFragmentOperation** from [AskMore](https://github.com/digicademy/AskMoreXtension/wiki#insertorreplaceannotatedfragmentoperation) by adding the possibility to fetch parts of the fragment from an external resource and adds the following arguments:

| Argument         | Description             |
|:-----------------|:------------------------|
| resourceLocation | The URL of the external resource containing the original elements. (You may use [AskMoreAnnotations](https://github.com/digicademy/AskMoreXtension/wiki#askmoreannotations) here.) |
| requestedElementLocation | An XPath expression identifying elements in the external resource that should be compared to the ones in the Document currently opened in the Author Mode. |
| namespacePrefixes | The namespace prefixes used in `requestedElementLocation`, `fragment` and/or `selectableNameExpression`, separated by new lines. (This list must contain as many values as the following one!) |
| namespaceURIs | The namespace URIs used in `requestedElementLocation`, `fragment` and/or `selectableNameExpression`, separated by new lines. (This list must contain as many values as the preceding one!) |
| dialogTitle | The title of the generated dialog. (defaults to _Import elements_) |
| selectableNameExpression | An XPath expression relative to the result(s) of `requestedElementLocation` that should be used to create selectable options in the generated dialog. |
| selectionLabel | The text that should displayed next to the selection. (defaults to _Choose element_) |

Please note that you may import one or more parts of the argument `fragment` by using ImportAnnotations.

### ImportElementsOperation
_org.adwmainz.da.extensions.importmore.operations.ImportElementsOperation_

Extends the built-in **InsertFragmentOperation** by adding the possibility to fetch one or more elements from an external resource and adds the following arguments (while removing the argument `fragment`):

| Argument         | Description             |
|:-----------------|:------------------------|
| resourceLocation | The URL of the external resource containing the original elements. (You may use [AskMoreAnnotations](https://github.com/digicademy/AskMoreXtension/wiki#askmoreannotations) here.) |
| requestedElementLocation | An XPath expression identifying elements in the external resource that should be compared to the ones in the Document currently opened in the Author Mode. |
| namespacePrefixes | The namespace prefixes used in `requestedElementLocation`, `equalElementExpression` and/or `selectableNameExpression`, separated by new lines. (This list must contain as many values as the following one!) |
| namespaceURIs | The namespace URIs used in `requestedElementLocation`, `equalElementExpression` and/or `selectableNameExpression`, separated by new lines. (This list must contain as many values as the preceding one!) |
| dialogTitle | The title of the generated dialog. (defaults to _Import elements_) |
| selectableNameExpression | An XPath expression relative to the result(s) of `requestedElementLocation` that should be used to create selectable options in the generated dialog. |
| localElementLocation | An XPath expression identifying elements in the Document currently opened in the Author Mode that should be compared to the ones from the external resource. |
| equalElementExpression | An XPath expression relative to the result(s) of `requestedElementLocation` that should be used to declare an external element as equal to a local one. |

### ImportToResultsViewOperation
_org.adwmainz.da.extensions.importmore.operations.ImportToResultsViewOperation_

Extends the **DisplayInResultsViewOperation** from [AskMore](https://github.com/digicademy/AskMoreXtension/wiki#displayinresultsviewoperation) by adding the possibility to fetch parts of the fragment from an external resource and adds the following arguments (while removing the argument `elementLocation`):

| Argument         | Description             |
|:-----------------|:------------------------|
| resourceLocation | The URL of the external resource containing the original elements. (You may use [AskMoreAnnotations](https://github.com/digicademy/AskMoreXtension/wiki#askmoreannotations) here.) |
| requestedElementLocation | An XPath expression identifying elements in the external resource that should be compared to the ones in the Document currently opened in the Author Mode. |
| namespacePrefixes | The namespace prefixes used in `requestedElementLocation`, `message` and/or `systemId`, separated by new lines. (This list must contain as many values as the following one!) |
| namespaceURIs | The namespace URIs used in `requestedElementLocation`, `message` and/or `systemId`, separated by new lines. (This list must contain as many values as the preceding one!) |

Please note that you may import one or more parts of the arguments `message` and/or `systemId` by using ImportAnnotations.


### InsertOrReplaceImportedElementOperation
_org.adwmainz.da.extensions.importmore.operations.InsertOrReplaceImportedElementOperation_

Extends the **InsertOrReplaceAnnotatedFragmentOperation** from [AskMore](https://github.com/digicademy/AskMoreXtension/wiki#insertorreplaceannotatedfragmentoperation) by adding the possibility to fetch a node from an external resource (instead of inserting a custom fragment) and adds the following arguments (while removing the argument `fragment`):

| Argument         | Description             |
|:-----------------|:------------------------|
| resourceLocation | The URL of the external resource containing the original elements. (You may use [AskMoreAnnotations](https://github.com/digicademy/AskMoreXtension/wiki#askmoreannotations) here.) |
| requestedElementLocation | An XPath expression identifying elements in the external resource that should be compared to the ones in the Document currently opened in the Author Mode. |
| namespacePrefixes | The namespace prefixes used in `requestedElementLocation`, separated by new lines. (This list must contain as many values as the following one!) |
| namespaceURIs | The namespace URIs used in `requestedElementLocation`, separated by new lines. (This list must contain as many values as the preceding one!) |


### IsInListCheckOperation
_org.adwmainz.da.extensions.importmore.operations.IsInListCheckOperation_

This custom operation is similar to the ImportToResultsViewOperation explained above in that it affects only the ResultsView of the Oxygen XML Editor. However, it displays only elements from an external resource if they are not found in the Document currently opened in the Author Mode and has the following arguments:

| Argument         | Description             |
|:-----------------|:------------------------|
| resourceLocation | The URL of the external resource containing the original elements. (You may use [AskMoreAnnotations](https://github.com/digicademy/AskMoreXtension/wiki#askmoreannotations) here.) |
| requestedElementLocation | An XPath expression identifying elements in the external resource that should be compared to the ones in the Document currently opened in the Author Mode. |
| namespacePrefixes | The namespace prefixes used in `requestedElementLocation`, separated by new lines. (This list must contain as many values as the following one!) |
| namespaceURIs | The namespace URIs used in `requestedElementLocation`, separated by new lines. (This list must contain as many values as the preceding one!) |
| localElementLocation | An XPath expression identifying elements in the Document currently opened in the Author Mode that should be compared to the ones from the external resource. |
| resultsTabName | The name of the tab in the Results View that should be used. (defaults to _Found differences_) |
| message | The message that should be displayed in the Results View next to each identified element (defaults to `Found difference`) |
| noResultMessage | The message that should be displayed if no elements are identified by `requestedElementLocation` (defaults to `The action returned no results`) |
