## 0. 여기서 만드는것
![](https://github.com/chwyym/Design-patterns/blob/master/img/Weather%20Station.png)

## 1. Observer Pattern을 사용하지 않은 예

```
public class WeatherData {
  // 인스턴스 변수 선언
  public void measurementsChanged() {
   float temp = getTemperature();
   float humidity = getHumidity();
   float pressure = getPressure();

   currentConditionsDisplay.update(temp, humidity, pressure);
   statisticsDisplay.update(temp, humidity, pressure);
   forecastDisplay.update(temp, humidity, pressure);
  }
}
```


 위 코드의 문제점은 currentConditionsDisplay, statisticsDisplay, forecastDisplay에서 볼 수 있듯이 구체적인 구현에 맞춰서 코딩했기 때문에 프로그램을 고치지 않고는 다른 디스플레이 항목을 추가/제거할 수 없다. 

## 2. Observer Pattern?
출판사 + 구독자 = 옵저버패턴
출판사를 주제(subject), 구독자를 옵저버(observer)라고 부른다는 것만 외우자.

이걸 좀 더 자세하게 풀어서 이야기하면,
구독자들이 출판사에 구독을 신청하면, 출판사는 새로운 책이 출간될 때마다 구독자들에게 책을 나눠준다고 생각하자. 그리고 구독자들은 구독을 원치않으면 구독을 취소할 수도 있다는 것과 동일한 개념.

즉, 하나의 주제(Subject)객체에 여러 옵저버(Observer) 객체들이 구독을 신청(add)하면, 주제 객체는 변경사항이 생길때마다(update) 옵저버들에게 변경데이터를 전달한다. 그리고 옵저버들은 해당 데이터가 더 이상 필요하지 않다면 구독 취소(remove)할 수도 있다.

좀 더 전문적으로 말하면, 옵저버패턴은 한 객체의 상태가 바뀌면 그 객체에 의존하는 다른 객체들한테 연락이 가고 자동으로 내용이 갱신되는 방식으로 일대다 의존성을 정의한다.

## 3. Observer Pattern : Class Diagram
![](https://github.com/chwyym/Design-patterns/blob/master/img/observerClassDiagram.png)

## 4. 느슨한 결합(Loose Coupling)
두 객체가 느슨하게 결합되어 있다는 것은, 그 둘이 상호작용을 하긴 하지만 서로에 대해 잘 모른다는 것을 의미.
옵저버 패턴에서는 주제와 옵저버가 느슨하게 결합되어 있는 객체 디자인을 제공.

## 5. Code Level Analysis
### 1) Subject Object
```
package observer;

import java.util.ArrayList;

public class WeatherData implements Subject { // 여기에서 볼 수 있듯이 얘는 Subject

    private ArrayList observers;
    private float temprature;
    private float humidity;
    private float pressure;

    public WeatherData() { // 생성자
        observers = new ArrayList();
    }

    @Override
    public void registerObserver(Observer o) { // 옵저버 등록
        observers.add(o);
    }

    @Override
    public void removeObserver(Observer o) { // 삭제
        int i = observers.indexOf(o); // 해당 옵저버 객체를 찾고
        if (i>=0) {
            observers.remove(i); // 삭제
        }
    }

    @Override
    public void notifyObservers() { // 변경이 일어나면 모든 객체에 변경 사항을 업데이트
        for (int i = 0; i<observers.size(); i++) {
            Observer observer = (Observer) observers.get(i); // 객체를 가져와서 업데이트
            observer.update(temprature,humidity,pressure);
        }
    }
    public void measurementsChanged() {
        notifyObservers();
    }

    public void setMeasurements(float temprature, float humidity, float pressure){ // 값을 set 하라는 명령이 들어오면
        this.temprature = temprature; //아래의 모든 변수의 값을 업데이트하고
        this.humidity = humidity;
        this.pressure = pressure; 
        measurementsChanged(); // 모든 옵저버에게 알림
    }

}
```

### 2) Observer Object 
```
package observer;

public class CurrentConditionsDisplay implements Observer, DisplayElement {
    private float temperature;
    private float humidity;
    private Subject weatherData;

    public CurrentConditionsDisplay(Subject weatherData) {
        this.weatherData = weatherData;
        weatherData.registerObserver(this); // 현재 객체를 Subject에 등록
    }

    @Override
    public void display() {
        System.out.println("Current conditions: "+temperature+"F degrees and "+humidity+"% humidity");
    }

    @Override
    public void update(float temp, float humidity, float pressure) { // update가 호출되면 기온/습도를 저장 후 display() 호출
        this.temperature = temp;
        this.humidity = humidity;
        display();
    }
}
```

## 6. 자바 내장 옵저버 객체
### 1) 사용
자바에 내장된 옵저버 패턴은 위에서 구현한 것과는 다르게 작동한다. 가장 큰 차이점은 주제객체에서 Observable 클래스를 확장하면서 addObserver, deleteObserver, notifyObservers 같은 메소드를 상속받는다. java.util.Observer를 호출해서 사용할 수 있다.

### 2) 단점
a. Observable이 클래스이기 때문에 서브클래스를 만들어야하며, 그래서 재사용성에 제약이 생기게 된다.
b. Observable 인터페이스라는 것이 없기 때문에 자바에 내장된 Observer API하고 잘 맞는 클래스를 직접 구현하는 것이 불가능하다.
c. Observable 클래스의 핵심 메소드를 외부에서 호출할 수 없다.

## 7. 결론
java 내장 객체보다는 만들어서 쓰는게 좋다 
