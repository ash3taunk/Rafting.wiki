### EnumSportType
1. Sport River Rafting 
2. Sport Bunjee Jumping
3. Sport Cliff Jumping
... more to add soon hopefully

### //Address of the Seller
`class Address{  `  
`String Playing Destination City;  `  
`String address;  `  
`String ContactNumber;  `  
`String ContactNumber2;  `  
`}  `  

### //seller details
`class Seller {`  
`int id;`  
`String name;`  
`EnumSportType type;`  
`Address address; //Consist of Playing Destination City,address, ContactNumber, ContactNumber2`  
`Location gpsLocation;`  
`List of Packages[]; // list of packages offerd by the seller, may contain derived of package class object`  
`}`  
If we have Sport specific Seller details, then we can Inherit Seller Class create new Class like `RiverRaftingSeller`  

### //Package class: defines package details offered by the seller
`class Package {  `  
`int id;  //default required  `  
`String name; //default required  `  
`Double Price; //Priceof the Package : default 0  `  
`bool IsWithAccomodation; //Is Hotel accommodation incluDED, default: false  `  
`String description;  `  
`int noOfPersonsIncluded; //default 1  `  
`Double additionalChargesPerPerson; //default 0  `  
`}  `  
Similar to seller, If we have Sport specific Package details then we can inherit Package class to have derived Package Class like `RiverRaftingPackage`  
As we have declared `list of Package` in `Seller `class. Here List element can be initiaised with any of the base or derived class of `Package`.  

Other Thinkable Areas:-
1. Payment Gateway  
2. Needs to create server to store all data in database.  
3. Type of database  
4. or abhi yaad ni ara.  