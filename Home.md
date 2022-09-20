****Soft Constraints**** 

Constraints declared with the keyword soft is called as soft constraints.  
If any conflict between class constraint and inline constraint leads to a randomization failure, From this, it is clear that it is not possible to override the class constraint by using inline constraint. So some test-case demand overrides the constraints, this can be done by using a soft keyword in class constraint.   

* **Syntax**  
`constraint constraint_name { soft variable_name > range ; }`  

* **Example**  
 
            class pack;  
            rand bit [0:3]a,b;   
            constraint addr_a{soft a>10;}
            endclass
  
            module test_1;
            initial begin
            pack pkh;
            pkh= new;
            for(int i =0; i<5;i++)
            begin
            void'(pkh.randomize() with {a>10;});
            $display("a=%0d value =%0d",i,pkh.a);
            end
            end
            endmodule  


***


****Disable constraint****  
Constraints in a class can be disabled using the **constraint_mode** method  
By default all the constraints will be enabled, during the randomization constraint user will not consider the disabled constraints.  

constraint_mode(1) means constraint block is enabled  
constraint_mode(0) means constraint block is disabled  
The default value of constraint_mode is 1, i.e enabled once the constraint block is disabled, it is required to make constraint_mode(1) enable back the constraint block. 

* **Synatx:**  
object_hanlde.constraint_block_name.constraint_mode(enable);   
enable == 1, constraint block enable  
enable == 0, constraint block disable   


* **Example**  

            class packet;
            rand  bit [3:0] data;
            constraint data_range { data inside {5,10,15}; }
            endclass

            module constraint_mode;
            packet pkt = new();
            initial begin

           $display("If constraint is mode is 1 it will display the 5,10,15");
           $display("If constraint is mode is 0 it will display the random values");

           $display("\t Before Constraint disable");
           $display("\t Value of constraint mode = %0d",pkt.data_range.constraint_mode());
           void'( pkt.randomize());
           $display("\tdata = %0d",pkt.data);

           pkt.data_range.constraint_mode(0);

           $display("After Constraint disable");
           $display("Value of constraint mode = %0d",pkt.data_range.constraint_mode());

           repeat(5) begin
           void'(pkt.randomize());
           $display("\tdata = %0d",pkt.data);
           end
           end
           endmodule   

Code explainu

 


 







 
