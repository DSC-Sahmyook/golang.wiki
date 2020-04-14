# A Tour of Go
- http://go-tour-kr.appspot.com 의 학습 자료를 기반으로 공부를 진행 했습니다.
- 기존에 알고있던 언어들과 전체적으로 비슷한 형태를 가지고 있었습니다. 그러나 분명 차이가 조금씩 있어서, 이해가 잘 가지 않은 부분도 존재했습니다.
- 다른 언어들과 비슷하나 군더더기를 덜어냈고, 장점을 취한 진보된 언어라는 느낌을 받았습니다. 

## 패키지

- 프로그램은 main 패키지에서 부터 실행을 시작합니다.

- Go 프로그램은 패키지로 구성되어 있다.

- 패키지 이름은 디렉토리 경로의 마지막 이름을 사용한다.

  

## 임포트

- 임포트를 통해 다양한 패키지를 불러와 사용할 수 있음.

  

## 익스포트 (Exported names)

- 패키지가 익스포트한 메서드, 변수, 상수를 사용할 수 있다.

- 접근할 수 있는 exported name은 첫 문자가 대문자로 시작 해야 한다.

  - ex) math.pi 는 에러가 발생하기 때문에,  math.Pi와 같이 사용해야함. 

    

## 함수

```go
package main

import "fmt"

func add(x int, y int) int {
    return x + y
}

func main() {
    fmt.Println(add(42, 13))
}

```

- 함수는 매개변수(인자)를 가질 수 있다.
- C, C++, Java 언어와 다르게 매개변수의 타입은 변수명 뒤에 명시합니다.
- 두 개 이상의 매개변수가 같은 타입(type)일 때, 같은 타입을 취하는 마지막 매개변수에만 타입을 명시하고 나머지는 생략할 수 있습니다.

```go
x int, y int
==
x, y int
```



## 여러 개의 결과 (Multiple results)

- 함수는 여러 개의 결과를 반환할 수 있습니다. (예제 코드에서의 함수는 두개의 문자열을 반환합니다.)

```go
# 아래부터 패키지 main과 패키지 임포트 생략
func swap(x, y string) (string, string) {
    return y, x
}

func main() {
    a, b := swap("hello", "world")
    fmt.Println(a, b)
}
```



## 이름이 정해진 결과 (Named results)

- 반환 값에 이름을 부여하면 변수처럼 사용할 수도 있습니다.
- 결과에 이름을 붙히면, 반환 값을 지정하지 않은 `return` 문장으로 결과의 현재 값을 알아서 반환합니다.



## 변수 (Variables)

- var을 사용하여 변수를 선언한다.
- 함수의 매개변수와 같이 타입은 문장 끝에 명시한다.



## 변수의 초기화

변수 선언과 함께 변수 각각을 초기화를 할 수 있습니다.

- 초기화를 하는 경우 타입(type)을 생략할 수 있습니다. 

- 변수는 초기화 하고자 하는 값에 따라 타입이 결정됩니다.

```go
var x, y, z int = 1, 2, 3
var c, python, java = true, false, "no!"

func main() {
    fmt.Println(x, y, z, c, python, java)
}
==
1 2 3 true false no!
```



## 변수의 짧은 선언

- 함수 내에서 `:=` 을 사용하면 `var` 과 명시적인 타입(e.g. int, bool) 을 생략할 수 있습니다.

- 그러나 함수 밖에서는 `:=` 선언을 사용할 수 없습니다.

```go
func main() {
    x, y, z := 1, 2, 3
    c, python, java := true, false, "no!"

    fmt.Println(x, y, z, c, python, java)
}
==
1 2 3 true false no!
```



## 상수 (Constants)

- 상수는 `const` 키워드와 함께 변수처럼 선언합니다.

- 상수는 문자(character), 문자열(string), 부울(boolean), 숫자 타입 중의 하나가 될 수 있습니다.

  

## 숫자형 상수 (Numeric Constants)

http://go-tour-kr.appspot.com/#15 (이해가 잘 안되는 부분)   
<< 연산자는 비트 연산자로 1 >> 2는 1*2^2와 같습니다. >>는 그 반대입니다.
   
1.2676506002282295e+29 = 1.2676506002282295*10^29 입니다.

- 숫자형 상수는 *정밀한 값(values)* 을 표현할 수 있습니다.타입을 지정하지 않은 상수는 문맥(context)에 따라 타입을 가지게 됩니다.



## For (반복문 for)

- Go 언어는 반복문이 `for` 밖에 없습니다.

- 기본적인 `for` 반복문은 C와 Java 언어와 거의 유사합니다. 다른점은 소괄호 ( )가 필요하지 않다는 것입니다.

- 하지만 실행문을 위한 중괄호 { } 는 필요합니다.
- C와 Java에서 처럼 전.후 처리를 제외하고 조건문만 표현할 수도 있습니다.

```go
func main() {
    sum := 0
    for i := 0; i < 10; i++ {
        sum += i
    }
    fmt.Println(sum)
}
```



## Go에서 "While" 사용하기

- 조건문만 표시하면 C언어에서 `while` 을 사용하듯 `for` 를 사용할 수 있습니다.

```go
func main() {
    sum := 1
    for sum < 1000 {
        sum += sum
    }
    fmt.Println(sum)
}
```



## 무한 루프

- for에서 조건문을 생략하면 무한 루프를 간단하게 표현할 수 있습니다.

```go
func main() {
    for {
    }
}
```



## 조건문 (If)

- `if` 문은 C와 Java와 비슷합니다. 
- 조건 표현을 위해 `( )` 는 사용하지 않습니다. 
- 하지만 실행문을 위한 `{ }` 는 반드시 작성해야합니다.

```go
func sqrt(x int) string {
    if x < 0 {
        return sqrt(-x) + "i"
    }
    return sqrt(x) + "i"
}
```

