
import java.util.Scanner;


public class ll1 {
    public static void main(String args[])
    {   int i;
       LinkedList l1=new LinkedList();
       Scanner sc=new Scanner(System.in);
       int n=sc.nextInt();
       for(i=0;i<n;i++)
       {
         l1.insert(sc.nextInt());
       }
       l1.insertAt(2, 100);
       l1.deleteAt(3);
       l1.show();
       
        
    }
    
}
class Node
{
    int data;
    Node next;
}
class LinkedList
{
    Node head;
    public void insert(int data)
    {
         Node n=new Node();
         n.data=data;
         n.next=null;
         if(head==null)
         {
             head=n;
            
         }
         else
         {
             Node n1=head;
             while(n1.next!=null)
             {
                 n1=n1.next;
             }
             n1.next=n;
             
         }
    }
    public void show()
    {
      Node n=head;
      while(n.next!=null)
      {
          System.out.println(n.data);
          n=n.next;
      }System.out.println(n.data);
    }
    public void insertAt(int index,int data)
    {
        Node n1=new Node();
        n1.data=data;
        n1.next=null;
        Node n=head;
        for(int i=0;i<index-1;i++)
        {
            n=n.next;
        }
        n1.next=n.next;
        n.next=n1;
    }
    public void deleteAt(int index)
            
    {
        Node n;
        n=head;
        for(int i=0;i<index-1;i++)
        {
            n=n.next;
        }
        Node n1;
        n1=n.next;
        n.next=n1.next;
    }
    
   
    
}