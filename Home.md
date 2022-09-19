****Soft Constraints**** 

Constraints declared with the keyword soft is called as soft constraints.  
If any conflict between class constraint and inline constraint leads to a randomization failure, From this, it is clear that it is not possible to override the class constraint by using inline constraint. So some test-case demand overrides the constraints, this can be done by using a soft keyword in class constraint.   

* **Syntax**  
constraint constraint_name { soft variable_name > range ; }  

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






 
