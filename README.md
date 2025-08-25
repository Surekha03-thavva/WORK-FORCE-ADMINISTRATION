# WORK-FORCE-ADMINISTRATION
//SALESFORCE PROJECT 
//To create a new Apex Class follow the below steps:
//Click on the file --> New --> Apex Class.
//Give the Apex Trigger name as “EmpInsert”, and select “Employee__c” from the dropdown for sObject.
//Click Submit.
//Now write the code logic here
//Code Snippet:


trigger EmpInsert on Employee__c (before insert) {

	for(Employee__c pass : Trigger.New){

	List<Employee__c> mynew = [SELECT Id, Name FROM Employee__c WHERE Employee_Name__c =: pass.Employee_Name__c];

		if(mynew.size() > 0){

        	pass.Name.addError('Employee with same name is existing');

     	} 

    }
}

//Save the code.(click on file --> Save)
