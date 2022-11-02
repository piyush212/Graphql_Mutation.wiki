Welcome to the Graphql_Mutation wiki!

first go to Altair and generate a token 
code for generate token

{
"username": "jdoe@example.com",
"password": "Password1"
}

go to header menu and give Authorization and paste the token after Bearer .
then  write the code in Altrair window  
mutation {
  editCustomerName(customerId: 2, firstName: "sharma", lastName:"piyush"){
    firstName
  lastName
  }
}