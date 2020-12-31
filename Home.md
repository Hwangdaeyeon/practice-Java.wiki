## 1일차
java 공부

* jdk 설치
* GitHub 연결

> 공부방법과 기본 환경설정

```
파트1. 시작

jdk -> Git -> commit(변경내용) ->
```

## 2일차
구구단 프로젝트

* 입/출력, 배열, 반복문, 조건문, 메소드, 클래스

> 기본

```
import java.util.Scanner;

public class GuguMain {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		System.out.println("입력");
		Scanner scanner = new Scanner(System.in);
		String inputValue = scanner.nextLine();
		String[] splitedValue = inputValue.split(",");
		
		int first = Integer.parseInt(splitedValue[0]);
		int second = Integer.parseInt(splitedValue[1]);
		
		for(int i = 2; i < (first+1); i++) {
			int[] result = Gugudan.calculate(second, i);
			Gugudan.print(result);
		}

	}

}
```