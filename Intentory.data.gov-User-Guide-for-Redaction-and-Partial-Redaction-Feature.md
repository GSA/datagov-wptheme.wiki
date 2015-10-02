## Redaction Legend 
* ![Redaction Icon](https://github.com/GSA/USMetadata/blob/develop/ckanext/usmetadata/public/redacted_icon.png) Redaction Icon
* ![Partial Redaction Icon](https://github.com/GSA/USMetadata/blob/develop/ckanext/usmetadata/public/partial_redaction.jpg)Partial Redaction Icon
* ![Clear Redaction Icon](https://github.com/GSA/USMetadata/blob/develop/ckanext/usmetadata/public/redaction_clear.png)Clear Redaction Icon


Inventory.data.gov allows agency users to redact certain metadata for their non-public and restricted public datasets. For some metadata fields, it is also possible to mark for partial redaction.

## Instructions on how to use Redaction / Partial Redaction Feature:

1)	To redact a particular metadata field value, click the   icon that is placed next to the metadata field label.  

2)	After the above step, a drop down field will appear below the metadata field, select the corresponding reason for redaction value in the drop down box.


3)	If a partial redaction of a field is required, after the above two steps are completed, highlight the part of the text that needs to be partially redacted, and then click the icon   to insert the necessary redaction tags in the metadata field.

4)	If “abc” text is partially redacted in a particular field, the below opening and closing tags will appear in the metadata field after completing step 3. 

 `[[REDACTED-EX B4]]abc[[/REDACTED]]`

5)	If “xyz” text needs to be partially redacted in the same field, follow the same steps in #3 for the “xyz” text, once the action is completed, below tags will appear.  If the reason code for the redaction needs to be changed for this text, the reason code value in the drop down box needs to be changed before performing the “Partial Redaction” action.

`[[REDACTED-EX B5]]xyz[[/REDACTED]]`


6)	To clear partial redactions that are added on a particular field, click on the   icon that is displayed below the metadata field.   

7)	When the metadata field supports the partial redaction feature, then only   (Partial Redaction) and   (Clear Redaction) icons will be displayed after the “FOIA Exception for Redaction” drop down value is selected. In fields where partial redaction is not available, only the R icon will be displayed.
