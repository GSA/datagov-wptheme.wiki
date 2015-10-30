## Redaction Legend 
![Redaction Icon] (https://www.data.gov/app/uploads/2015/10/redacted_icon.png) **-** Redaction Icon

![Partial Redaction Icon] (https://www.data.gov/app/uploads/2015/10/partial_redaction.jpg) **-** Partial Redaction Icon

![Clear Redaction Icon] (https://www.data.gov/app/uploads/2015/10/redaction_clear.png) **-** Clear Redaction Icon


Inventory.data.gov allows agency users to redact certain metadata for their non-public and restricted public datasets. For some metadata fields, it is also possible to mark for partial redaction.

## Instructions on how to use Redaction / Partial Redaction Feature:

1)	To redact a particular metadata field value, click the ![Redaction Icon] (https://www.data.gov/app/uploads/2015/10/redacted_icon.png) icon that is placed next to the metadata field label.  

2)	After the above step, a drop down field will appear below the metadata field, select the corresponding reason for redaction value in the drop down box.


3)	If a partial redaction of a field is required, after the above two steps are completed, highlight the part of the text that needs to be partially redacted, and then click the icon ![Partial Redaction Icon] (https://www.data.gov/app/uploads/2015/10/partial_redaction.jpg) to insert the necessary redaction tags in the metadata field.

4)	If “abc” text is partially redacted in a particular field, the below opening and closing tags will appear in the metadata field after completing step 3. 

 `[[REDACTED-EX B4]]abc[[/REDACTED]]`

5)	If other text than the original "abc" text, let's call it “xyz” text, needs to be partially redacted in the same field, follow the same steps in #3 for the “xyz” text. Once the action is completed, the below tags will appear.  If the reason code for the redaction needs to be changed for this text, the reason code value in the drop down box needs to be changed before performing the “Partial Redaction” action.

`[[REDACTED-EX B5]]xyz[[/REDACTED]]`

6)      To clear a full redaction on a particular field, select the "Select FIOA Exemption Reason for Redaction" value from the dropdown under the field.

7)	To clear partial redactions that are added on a particular field, click on the ![Clear Redaction Icon] (https://www.data.gov/app/uploads/2015/10/redaction_clear.png) icon that is displayed below the metadata field.  

8)	When the metadata field supports the partial redaction feature, then only ![Partial Redaction Icon] (https://www.data.gov/app/uploads/2015/10/partial_redaction.jpg) (Partial Redaction) and ![Clear Redaction Icon] (https://www.data.gov/app/uploads/2015/10/redaction_clear.png) (Clear Redaction) icons will be displayed after the “FOIA Exception for Redaction” drop down value is selected. In fields where partial redaction is not available, only the R icon will be displayed.

Once all of the redaction updates have been made, click the "Update Dataset" button. All redactions will be noted on the page with the ![Redaction Icon] (https://www.data.gov/app/uploads/2015/10/redacted_icon.png) icon. All information that has been redacted, whether it's partially or fully, will be displayed on the page as ~~strikethrough text~~. All redactions will be displayed on the Dataset Listing, Dataset View, and Organization pages. 
