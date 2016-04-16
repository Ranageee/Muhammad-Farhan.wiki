Welcome to the Muhammad-Farhan wiki!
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
public class Stack {
    public int [] stk=new int[10];
    int top=-1;
    void push(int n){
        if(this.top>=10)
            System.out.println("Stack is already full");
        else{
            this.top=this.top+1;
            stk[this.top]=n;
        }
        
        
    }
    int pop(){
        int x=0;
        if(this.top==-1)
            System.out.println("there is no item in the stack");
        else{
             x=this.stk[top];
            this.top=this.top-1;
            
        }
        return x;
        
        }
    
    void display(){
        
        if(this.top==-1)
            System.out.println("stack is empty");
        else
        {
            for(int n=this.top; n>=0; n--)
                System.out.println(stk[n]);
        }
    }
    public static void main(String [] args){
        Stack obj=new Stack();
        obj.push(5);
        obj.push(4);
        obj.push(8);
        obj.push(9);
        obj.push(7);
        obj.push(8);
        System.out.println("display before pop");
        obj.display();
        
        obj.pop();
        System.out.println("display after pop");
        obj.display();
    }
    
}

