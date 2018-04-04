## Strategy Pattern
### Strategy.java
```java
public interface Strategy {
	public double operation(int num1, int num2);
}
```

### Add.java
```java
public class Add implements Strategy {

	@Override
	public double operation(int num1, int num2) {
		return num1 + num2;
	}
}
```

### Multiply.java
```java
public class Multiply implements Strategy{

	@Override
	public double operation(int num1, int num2) {
		return num1*num2;
	}
}
```

### Manager.java
```java
public class Manager implements Strategy{

	private Strategy strategy;
	
	public void setStrategy(Strategy strategy){
		this.strategy = strategy;
	}

	@Override
	public double operation(int num1, int num2) {
		return this.strategy.operation(num1, num2);
	}
}
```
### Main.java
```java
public class Main {

	public static void main(String[] args) {

		Manager manager = new Manager();
		manager.setStrategy(new Add());
		double result = manager.operation(5, 4);
		System.out.print(result);
	}
}
```