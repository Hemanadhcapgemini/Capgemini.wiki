input{
     jdbc{
       #MYSQL jdbc connection string to our database,dbname
       jdbc_connection_string=>"jdbc:mysql://localhost:3306/world"
       #The user we wish to execute our statement
       jdbc_user=>"root"
       #The user password
       jdbc_password=>"admin"
       #the path to our downloaded jdbc driver
       jdbc_driver_library=>"/home/Elastic_search/logstatsh-2.2.2/drivers/com.mysql.jdbc"
       #Name of hte driver class for mysl
       jdbc_driver_class => "com.mysql.jdbc.Driver"
       #Query
       statement => "select * from world.Country;"
       }
}
output{

     redis{
        data_type => list
        key => country
      }

}