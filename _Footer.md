## ,말고 " "으로 두개의 숫자를 입력받아서 함수를 만들어보았다

```
import java.util.Scanner;

public class Gugudan{
	
	public static void main(String[] args) {
		
		System.out.println("What are your numbers?");
		Scanner sc = new Scanner(System.in);
		int num1 = sc.nextInt();
		int num2 = sc.nextInt();
		
		int[] result = new int[num1 * num2];
		
		for(int j=1; j<num2+1;j++) {
		for(int i=1; i<num1+1; i++) {
			result[i-1] = num1 * num2;
			System.out.println(i + " * " + j + " = " + i * j);
		}
		
		}
		
	}
}
```