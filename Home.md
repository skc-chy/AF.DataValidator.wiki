## Introduction

AF.DataValidator is a static data validation framework which can be used for any Dot net project. Data validation rule can be define by decorating DTO object. 

For each type of validation, like Guid, Numeric, Required field, Attribute needs to be define for properties.

The best part of this framework is, it consider validation rule per operations. 
Lets take an example of an Employee module. In case of Insert operation, Gender, Email ID field is mandatory. But in case of Update operation, these fields not required to update. 

The framework also support multi-lingual validation message.

## Step by Step implementation guide of AF.DataValidator

Open Visual Studio and create new Console project. 

Now, go to nuget package manager and install package AF.DataValidator. 


`install-package AF.DataValidator`


Add DTO class **ValidationEntity**. We will define validation rules in this DTO class.

### How it works?

The framework validate static data like Required field, Numeric field, Compare two field. We need to decorate DTO object by defining Attribute for each & every properties. Every Attribute represent a validation rule. We can define multiple validation rule (i.e Attribute) for each properties. 

These validation rules applied on properties per operation basis. While defining the attribute, we need to mention (parameter), for which operations(Insert/Update/Delete) rule would be applied.

### Steps to decorate DTO

Open the class **ValidationEntity** and inherit interface **IAFValidation**. 

Implement property **ValidateOperation** in the class. This property needs to be set before sending the DTO object to the validation engine.

Write validation Attribute for properties. See code below.


`[AFGuidValidator(typeof(Resource), "ID", new[] { ValidateOperations.Add, ValidateOperations.Update })]`
`public Guid EmpID { get; set; }`


First two parameter of the attribute is type of the resource file and Message ID define in the resource file.
If validation fails, then corresponding message from Resource file would return to display in UI. If the application is multi-lingual, then it support to display validation message as per culture.

If the application is not multi-lingual or you do not want to use resource file, then you can hard code the validation message. See code below.


`[AFRequiredFieldValidator("Name could not be blank", new[] { ValidateOperations.Add })]`
`public string Name { get; set; }`


The last parameter of the Attribute is an array of operations. The property would be validate against these array of operations. 

### How to Validate the DTO?

First, create the instance of DTO class and fill data. 

Now, set the **ValidateOperation** as per operation you want to perform (Insert/Update/Delete). 

Now pass the object of DTO class to the validator, it will return **ValidationResult**. 

The **ValidationResult** object contain **IsValid** and **List<Message>**. If the DTO object pass all validation rule, then the **IsValid** would be True and **List<Message>** would be empty. In case, the DTO object fails the validation, **IsValid** would be false and the **List<Message>** contain validation message to display.


`var employeeEntity = new ValidationEntity();`                                          
`employeeEntity.EmpID = Guid.NewGuid();`                                            
`employeeEntity.Name = txtName.Text;`                                                       
`employeeEntity.Address = txtAddress.Text;`                                                     
`employeeEntity.Phone = txtPhone.Text;`                                                  
`employeeEntity.EMail = txtEMail.Text;`                                                         

` //Set Add operation`                                                                  
 `employeeEntity.ValidateOperation = ValidateOperations.Add;`                                       

 `try`                                                                                             
 `{`                                                                                           
 `var validateResult = AFValidator.DataValidation(employeeEntity);`                                     
 `if (validateResult.IsValid)`                                                                          
 `{`                                                                                             
 
 `var dataAccessLayer = new ValidationDemoDAL();`                                                      
 `var result = dataAccessLayer .AddEmployee(employeeEntity);`                                           
  
 `if (result.IsValid)`                                                                                
 `{`                                                                                                  
 `lblMessage.Text = "Record added successfuly";`                                                               
 `}`                                                                                                
`}`                                                                                                   
`else`                                                                                             
`{`                                                                                                           
 `lblMessage.ForeColor = Color.Red;`                                                                        
 `foreach (var msg in result.Message)`                                                              
 `lblMessage.Text += msg + "<br/>";`                                                             
`}`                                                                                    
`}`                                                                                                        
`catch (Exception ex){}`                                                                           

The framework support below validation Attributes.

1) AFGuidValidator
2) AFRequiredFieldValidator
3) AFDateRangeValidator
4) AFNumericRangeValidator
5) AFRegexValidator
6) AFStringRangeValidator
7) AFPropertyComparisonValidator

**If you have any comments or suggestions, Please write to : skc.chy@gmail.com with subject line : AF.DataValidator**


