/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package oop;

/**
 *
 * @author Rana farhan
 */
public class Sorting {
    public int [] a;
    public int num;
    public Sorting(int [] s){
        this.a=s;
       
        
    }
    public void sort(){
        int temp = 0, x;
        for(x=0; x<this.a.length; x++)
        {
            if(this.a[x]>this.a[x+1])
            {
                temp=this.a[x];
                this.a[x]=this.a[x+1];
                this.a[x+1]=temp;
            }
        }
    }
        void display(){
        for(int x=0; x<this.a.length; x++)
            System.out.println(this.a[x]);
        
                
                
                
    }
    public static void main(String [] args){
        int[] a={2,6,7,8,0,5};
        Sorting  obj= new Sorting(a);
         obj.sort();
         obj.display();
       
    
    }
}
    
    
    
            
            

    
 
    
    
