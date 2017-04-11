Building Custom Drill Function using Drill API in Java 

Prerequisites :
•	Oracle Java SE Development (JDK) Kit 7 or later
•	Apache Drill 1.1 or later
•	Maven 3.0 or later

Two types of Functions can be build – Simple or Aggregate Functions
Simple Function operates on single row and produces single row as output.
Aggregate Function operates on multiple input rows and produces single row as output. Groupby clause is needed along with Aggregate Function to produce the output.

Step : 1
Adding Dependencies in Maven
<dependency>
     <groupId>org.apache.drill.exec</groupId>
     <artifactId>drill-java-exec</artifactId>
     <version>1.1.0</version>
 </dependency>

Step : 2
Adding Annotations to the function template

@FunctionTemplate(
        name = "randomco",
        scope = FunctionTemplate.FunctionScope.SIMPLE,
        nulls = FunctionTemplate.NullHandling.NULL_IF_NULL
)

Here,name will be the Function name to be used in Drill query, scope specifies whether it is Simple or Aggregate and nulls to decide how to handle the null values.
 
Eg : Select RANDOMCO(…) from Testtable;

Step : 3
Writing Java Class

Write a java class which implements DrillSimpleFunc. This interface has two methods which needs to be overridden. Setup() and eval().

(In this case, I am writing a Custom function which will derive a random latitude and longitude values from set of geo lat,long columns. )

Define Input Params and Output Params which will be passed to this function.
In this case there are 8 columns to be taken as input parameters. 

If Parameter passing to function is a constant instead of Column name . We need to specify for example : @Param(constant = true).

Because the output is varchar , we need to inject a buffer that drill uses for output.


public class RandomCoordinates implements DrillSimpleFunc {

	@Param
	VarCharHolder lat_1;
	
	@Param
	VarCharHolder long_1;
    
	@Param
	VarCharHolder lat_2;
    
	@Param
	VarCharHolder long_2;
    
	@Param
	VarCharHolder lat_3;
    
	@Param
	VarCharHolder long_3;
    
	@Param
	VarCharHolder lat_4;
    
	@Param
	VarCharHolder long_4;
    
	@Output
	 VarCharHolder out;

    @Inject
    DrillBuf buffer;

public void setup() {}

Public void eval(){}

}

Step 4:
Building the required logic inside eval method.

public void eval() {
//Get 8 coordinates from input and derive a random coordinate

float rlat = (float) 0.0;

float rlong = (float) 0.0;
    	
float lat1 = Float.parseFloat(org.apache.drill.exec.expr.fn.impl.StringFunctionHelpers.getStringFromVarCharHolder(lat_1));

float long1 = Float.parseFloat(org.apache.drill.exec.expr.fn.impl.StringFunctionHelpers.getStringFromVarCharHolder(long_1));
        
float lat2 = Float.parseFloat(org.apache.drill.exec.expr.fn.impl.StringFunctionHelpers.getStringFromVarCharHolder(lat_2));

float long2 = Float.parseFloat(org.apache.drill.exec.expr.fn.impl.StringFunctionHelpers.getStringFromVarCharHolder(long_2));
        
float lat3 = Float.parseFloat(org.apache.drill.exec.expr.fn.impl.StringFunctionHelpers.getStringFromVarCharHolder(lat_3));

float long3 = Float.parseFloat(org.apache.drill.exec.expr.fn.impl.StringFunctionHelpers.getStringFromVarCharHolder(long_3));
        
float lat4 = Float.parseFloat(org.apache.drill.exec.expr.fn.impl.StringFunctionHelpers.getStringFromVarCharHolder(lat_4));

float long4 = Float.parseFloat(org.apache.drill.exec.expr.fn.impl.StringFunctionHelpers.getStringFromVarCharHolder(long_4));
   
// Logic to build Random Coordinates from geo boundary coordinates
     
 if(lat4 > lat2)
 {
    rlat = (float) (Math.random() * (lat4 - lat2) + lat2);   		
    	
 }
  else
  {
    rlat = (float) (Math.random() * (lat2 - lat4) + lat4);
  }
    	
  if( long3 > long1)
   {
     rlong = (float) Math.random() * (long3 - long1) + long1;
    }
   else
   {
     rlong = (float) Math.random() * (long1  - long3) + long3; 
   }
    	
        
        String outputvalue = rlat + ","  + rlong;
        
     // put the output value in the out buffer
        out.buffer = buffer;

        out.start = 0;

        out.end = outputvalue.getBytes().length;

        buffer.setBytes(0, outputvalue.getBytes());
        
        
    }

Complete Code :

https://github.com/n00bc0der89/DrillCustomFunction.git

Preparing Package :

For drill, both source and class are required for necessary code generation. Drill uses the compiled code to access the annotations and uses the source code to do code generation.

In pom.xml 

<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-source-plugin</artifactId>
    <version>2.4</version>
    <executions>
        <execution>
            <id>attach-sources</id>
            <phase>package</phase>
            <goals>
                <goal>jar-no-fork</goal>
            </goals>
        </execution>
    </executions>
</plugin>

Add a drill-module.conf File to Resources

Add a drill-module.conf file in the resources folder of your project. 
The presence of this file tells Drill that your jar contains a custom function. Put the following line in the drill-module.config:


drill {

  classpath.scanning {
    base.classes : ${?drill.classpath.scanning.base.classes} [
      org.customdrill.drill_simple_randomco.RandomCoordinates
    ],
    packages : ${?drill.classpath.scanning.packages} [
      org.customdrill.drill_simple_randomco
    ]
  }
}


Build and Deploy the Function

Build the function using mvn package:

mvn clean package

Maven generates two JAR files:

The default jar with the classes and resources (drill-simple-randomco-1.0.jar)

A second jar with the sources (drill-simple-randomco-1.0-sources.jar)

Add the JAR files to Drill, by copying them to the following location:

<Drill installation directory>/jars/3rdparty

Once adding the jar files, Restart drill and test the query.

Select RANDOMCO(
place_coordinate1_lat,
place_coordinate1_lng,
place_coordinate2_lat,
place_coordinate2_lng,
place_coordinate3_lat,
place_coordinate3_lng,
place_coordinate4_lat,
place_coordinate4_lng) as Random,
place_coordinate1_lat,
place_coordinate1_lng,
place_coordinate2_lat,
place_coordinate2_lng,
place_coordinate3_lat,
place_coordinate3_lng,
place_coordinate4_lat,
place_coordinate4_lng from `hive_social_media`.`default`.`newtwittercategorystream` where place_coordinate1_lat <> 'null' limit 3
