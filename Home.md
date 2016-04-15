Welcome to the 2nd-assiment-oop wiki!
afshan khalil 55


package stack;

public class Stack
 {

 public int[] stk=new int[10]; 

public int top;

public Stack()

{

    this.top=-1;

}


public boolean isFull()

{

   
 return this.top==10-1;

}

public boolean isEmpty()

{

    return this.top==-1;
}


public void push(int n)

{

    if(isFull()==true)
 
    {

       
 System.out.println("stack is full");

    }


    else

    {

        this.top=this.top+1;

        stk[this.top]=n;
    }


}

public void display()

{
    if(isEmpty()==true)

    {

        System.out.println("stack is empty");
    }

    else

    {

        System.out.println("\ndisplay the stack elements:");

        for(int c=this.top;c>=0;c--)
 {

             System.out.print(stk[c] + " ");

        }


        System.out.println();
    }

}

public int pop(){

    int n = 0;

    if(isEmpty()==true)

    {

       
 System.out.print("stack is empty, not possible to pop any element");

    }


    else

    {

        System.out.print("pop element=");

        n=this.stk[this.top];

        this.top=this.top-1;

        System.out.print(n + " ");


    }

    return n;

}
public static void main(String[] args)

{

    Stack stkObj=new Stack();

    stkObj.push(55);

    stkObj.push(44);

    stkObj.push(32);

    stkObj.display();

    stkObj.pop();

    stkObj.display();

}

}