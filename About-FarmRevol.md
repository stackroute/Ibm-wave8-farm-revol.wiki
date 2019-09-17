Problem Statement: Today more people are willing to pay more for getting good quality food crops because of use of heavy pesticides used by farmers in order to cope up with the market demands. Also this creates a heavy toll on the farmers because of multiple factors like middle-man, sudden decline in market demands etc.

Our solution approach: Our solution provides a platform for both farmers and consumers to directly trade crops as per the consumers' requirement needs. This disrupts the existing market value chain by removing the need for the middle-man and helps both consumers and farmers to get good quality crops (as farmers will know the exact amount of crops that they need to grow and don't have to go for quantity over quality) and also the farmers as they don't have to go through the middle-man for selling their crops and can make more profits rather than undergo distress selling.


1.REGISTRATION:
    • Farmer Registration
    • Consumer Registration
2. STAKEHOLDERS:
    • Farmers
    • Consumers
    • Middle-man
    • Whole Salers
    • Pesticide Sellers
    • Transportation agencies
    • Shareholders of the company
3. FEATURES:
    • Communication establishment for Farmer and Consumer.
    • A chat bot for communication purpose
4. USER-FLOW:
    • Landing-Page
    • Common Login Page for Consumer and Farmer
    • Farmer Registration
    • Farmer Landing Page ->Edit-Profile for Farmer ->Farmer can Upload farm ->Farmer can update farm details - 
    >Farmer can delete farm ->Farmer can view orders he got
    • Farmer Logout
    • Consumer Registration
    • Consumer Landing Page -> Can see Recommended lands ->Consumer can Search for crops ->Consumer can book the 
    land after searching for desired crop  -> Consumer can view his orders
    • Consumer Logout
    • A chat bot will be there in every page for helping.
    5. MICROSERVICES:
    • Login Microservice - Its contains fields like email and password and role based authentication is done 
    along with forgot password.
    • Farmer Microservice- It contains Farmers details like Full Name,email,password,phone number,Aadhar,Address 
    and list of lands that are uploaded by farmer
    • Consumer Microservice- It contains Consumer details like FullName,password,email,phone number,address.
    • Booking Microservice-It modifies the consumer Orders and farmer Orders  and sends the data to the consumer 
    microservice and farmer microservice respectively.
    • Search Service- It contains lands based on crop. A consumer can search any crop and get the lands where 
      that crop is grown
    • Recommendation Microservice- DonationId,CauseID,RecipientId,DonorId,Amount(MongoDb).
    • Recommendation Microservices-
6. LOGIN SCREEN:
    • Email ID
    • Password
    • Register as either farmer or consumer if new user
7. FARMER INFORMATION:
    • Full Name
    • Mail Id
    • Phone Number
    • Password
      
8. CONSUMER INFORMATION:
    • Name
    • Mail Id
    • Phone Number
    • Password
      
9.FORGOT PASSWORD:
    • EmailId
    • Password
