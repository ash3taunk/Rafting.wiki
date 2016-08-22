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
`class Seller {  `  
`int id;  `  
`String name;  `  
`EnumSportType type;  `  
`Address address; //Consist of Playing Destination City, String address, String ContactNumber, String ContactNumber2  `  
`Location gpsLocation;  `  
`List of Packages[]; // list of packages offerd by the seller  `  
`}  `  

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

