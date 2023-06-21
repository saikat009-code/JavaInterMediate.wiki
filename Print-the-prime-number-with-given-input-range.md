Welcome to the JavaInterMediate wiki!
import java.util.*;
public class HelloWorld{

     public static void main(String []args){
        System.out.println("Hello, World!");
        Scanner sc = new Scanner(System.in);
        int a = sc.nextInt();
        
        for(int i=2; i<=a; i++){
            boolean numPrime = isPrime(i);
            if(numPrime){
                System.out.print(i);
            }else{
                continue;
            }
        }
        
     }
     
     public static boolean isPrime(int a){
         boolean r = true;
         for(int i=2; i<a; i++){
             if(a%i == 0){
                 r = false;
             }
         }
         return r;
     }
}