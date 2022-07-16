Welcome to the POAP_RoadMapMaker wiki!

an OfficeScript can be triggered with PowerAutomate using variables in the main() function.

![image](https://user-images.githubusercontent.com/30213320/179343388-e24384fc-2847-48be-81e4-ae680fe38e64.png)

The date fields appear automatically in the Run Script widget. In the example below, the default typescript  function which is automatically created when you create a new script -> main(workbook:ExcelScript.workbook),  was extended to include 2 string inputs. Notice the 'from: string', is required too: 
<br>
function main(workbook: ExcelScript.Workbook, from: string, powerAutomateStartDate:string,powerAutomateEndDate:string) {..}
The dates are entered as a string which needs to then be converted to date using the standard TypeScript approach as follows:
<br>
//Parse the received date string from PowerAutomate to determine the start and end dates for the RoadMap*/
 
  var startDate = new Date (powerAutomateStartDate);
  var endDate = new Date (powerAutomateEndDate);
<br>
![image](https://user-images.githubusercontent.com/30213320/179343488-c3e4914c-6130-4b2a-87a3-493977a6ebae.png)
