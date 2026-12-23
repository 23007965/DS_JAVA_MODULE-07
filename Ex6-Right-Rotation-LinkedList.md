# Ex6 Right Rotation LinkedList
## DATE: 16.09.2026 
## AIM:
To write a Java  program to:
Create a singly linked list.
Rotate the linked list to the right by k positions.
Display the rotated linked list.
## Algorithm
1. Start the program.  
2. Define an interface-like class `NestedInteger` that can represent either a single integer or a nested list.  
3. Use a stack or recursion to flatten all integers from the nested list into a single list.  
4. Store the flattened list and maintain an index to track the current element.  
5. Implement `next()` to return the next integer and `hasNext()` to check if more integers exist.  
6. Test the iterator with a sample nested list.  
7. Stop the program.  

## Program:
```
Program to  Right Rotation LinkedList
Developed by: P PARTHIBAN
RegisterNumber:  212223230145
```
```java
import java.util.Scanner;

public class RotateLinkedList {
    public static Node rotate(Node head, int k) {
        if (head == null || head.next == null || k == 0) return head;
        Node last = head;
        int length = 1;
        while (last.next != null) {
            last = last.next;
            length++;
        }

        last.next = head;

        int stepsToNewHead = length - k % length;
        Node newTail = head;
        for (int i = 1; i < stepsToNewHead; i++) {
            newTail = newTail.next;
        }

        Node newHead = newTail.next;
        newTail.next = null;

        return newHead;
    }

    public static void display(Node head) {
        Node current = head;
        System.out.print("LinkedList: ");
        while (current != null) {
            System.out.print(current.data + " ");
            current = current.next;
        }
        System.out.println();
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        Node head = null, tail = null;

        int n = scanner.nextInt();
        for (int i = 0; i < n; i++) {
            Node newNode = new Node(scanner.nextInt());
            if (head == null) {
                head = tail = newNode;
            } else {
                tail.next = newNode;
                tail = newNode;
            }
        }

        int k = scanner.nextInt();
        head = rotate(head, k);
        display(head);
        scanner.close();
    }
}

class Node {
    int data;
    Node next;
    Node(int data) {
        this.data = data;
        this.next = null;
    }
}

```
## Output:

<img width="881" height="204" alt="image" src="https://github.com/user-attachments/assets/a7839ae9-25c3-48ff-8bc6-6baba9e660f3" />


## Result:
Thus, the C program to perfom right rotation on linked list is implemented successfully.
