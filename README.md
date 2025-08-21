# [내일배움캠프 언리얼5기] 자원 관리

## 1. 학습 키워드

>## 메모리 자원 관리

>## 스마트 포인터

>## 언리얼엔진의 메모리 관리

## 2. 학습 내용

>## 메모리 자원 관리

## 1. 스택 메모리

대부분의  변수는 스택 메모리로 할당되며, 

변수의 생존 주기가 끝나면 선언시 할당된 메모리가 자동으로 회수됩니다.

변수의 생존주기는 가장 가까운 마침 괄호 `}`이다.

```cpp

#include <iostream>
using namespace std;

void func1() {
    int a = 10;  // 지역 변수 'a', stack 메모리에서 관리됨
    cout << "func1: a = " << a << endl;
}  // func1()이 종료되면 'a'는 소멸됨

int main() {
    func1();  // func1() 호출
    // 'a'는 func1() 호출 중에만 존재하고, 함수 종료 후 소멸됨
    // cout << "func1: a = " << a << endl;
    // 컴파일 에러
    return 0;
}
```

## 2. 힙 메모리

스택 메모리는 자동으로 회수되는 장점이 있지만

할당 가능한 메모리 크기가 제한적이고 

생존주기에서 벗어나면 자동으로 회수되서 

함수 밖에서 사용하기 매우 어렵습니다.

힙 메모리를 사용하면 사용자가 직접 관리해서

new를 사용해 메모리가 필요할때 생성하고 

delete를 사용해 필요 없을 때까지 메모리를 사용할 수 있습니다.

```cpp

#include <iostream>
using namespace std;

void createDynamicArray() {
    int size;
    cout << "Enter the size of the array: ";
    cin >> size;  // 배열 크기를 사용자로부터 입력받음

    if (size > 0) {
        int* arr = new int[size];  // 입력받은 크기만큼 동적 배열 생성
        for (int i = 0; i < size; ++i) {
            arr[i] = i * 2;  // 배열 초기화
            cout << "arr[" << i << "] = " << arr[i] << endl;
        }
        delete[] arr;  // 동적으로 할당한 배열 메모리 해제
    } else {
        cout << "Invalid size!" << endl;
    }
}

int main() {
    createDynamicArray();
    return 0;
}

```

## 3. 메모리 누수

동적으로 할당한 메모리를 사용한 이후 제대로 해제하지 않으면, 사용하지 않는 메모리가 계속 쌓이게 됩니다.

이러면 프로그램이 점점 더 많은 메모리를 할당히여 결국 사용할 메모리가 부족해집니다.

>## 스마트 포인터

이렇게 C++에서는 사용자가 직접 메모리를 관리하면서 다양한 오류를 방지해야 합니다.

C++에서는 이런 문제를 도와주기 위해 다양한 스마트 포인터를 제공합니다.

스마트 포인터는 new나 delete를 사용하지 않고도 자동으로 메모리를 관리합니다.

## 1. unique_ptr

unique_ptr은 객체에 대한 단일 소유권을 관리합니다.

즉 unique_ptr은 포인터의 메모리에 대한 접근을

단 하나의 포인터만 유일하게 메모리를 소유하고 있게 설정할 수 있으며

이 소유권은 오직 move를 통해서만 변경 가능합니다.

```cpp

unique_ptr은 객체 소유권을 관리하는 스마트 포인터입니다. 
즉, 단 하나의 포인터만 객체를 소유할 수 있습니다.
소유권의 개념만 있기 때문에 복사 혹은 대입이 불가능합니다. 
이걸 시도하는 순간 컴파일 에러가 발생합니다.
[코드스니펫] 기본적인 uinque_ptr 사용법
#include <iostream>
#include <memory> // unique_ptr 사용
using namespace std;

int main() {
    // unique_ptr 생성
    unique_ptr<int> ptr1 = make_unique<int>(10);

    // unique_ptr이 관리하는 값 출력
    cout << "ptr1의 값: " << *ptr1 << endl;

    // unique_ptr은 복사가 불가능
    // unique_ptr<int> ptr2 = ptr1; // 컴파일 에러 발생!

    // 소유권 이동 (move 사용)
    unique_ptr<int> ptr2 = move(ptr1);

    if (!ptr1) {
        cout << "ptr1은 이제 비어 있습니다." << endl;
    }
    cout << "ptr2의 값: " << *ptr2 << endl;

    // 범위를 벗어나면 메모리 자동 해제
    return 0;
}

```

## 2. shared_ptr

shared_ptr은 현재 객체를 참조하는 포인터의 개수를 카운팅합니다(레퍼런스 카운트).

만약 포인터의 개수가 0이 되면 자동으로 객체의 메모리를 해제합니다.

```cpp

#include <iostream>
#include <memory> // shared_ptr 사용
using namespace std;

int main() {
    // shared_ptr 생성
    shared_ptr<int> ptr1 = make_shared<int>(10);

    // ptr1의 참조 카운트 출력
    cout << "ptr1의 참조 카운트: " << ptr1.use_count() << endl; // 출력: 1

    // ptr2가 ptr1과 리소스를 공유
    shared_ptr<int> ptr2 = ptr1;
    cout << "ptr2 생성 후 참조 카운트: " << ptr1.use_count() << endl; // 출력: 2

    // ptr2가 범위를 벗어나면 참조 카운트 감소
    ptr2.reset();
    cout << "ptr2 해제 후 참조 카운트: " << ptr1.use_count() << endl; // 출력: 1

    // 범위를 벗어나면 ptr1도 자동 해제
    return 0;
}

```

## 3. weak_ptr

shared_ptr는 메모리를 참조하는 포인터의 개수를 관리하기 편하지만

순환참조가 발생하는 경우가 생깁니다.

weak_ptr는 이럴때 레퍼런스 카운트를 증가시키지 않게 

약한 참조방식을 사용하는 스마트 포인터입니다.

순환참조가 일어나는 코드

```cpp

#include <iostream>
#include <memory>

using namespace std;
class B; 
class A {
public:
    shared_ptr<B> b_ptr;
    ~A() { cout << "A destroyed\n"; }
};

class B {
public:
    shared_ptr<A> a_ptr;
    ~B() { cout << "B destroyed\n"; }
};

int main() {
    auto a = make_shared<A>();
    auto b = make_shared<B>();

    a->b_ptr = b;
    b->a_ptr = a;

    // 컴파일 시 소멸자가 소환되지 않는다.
    return 0;
}
```
			- a와 b가 서로를 참조하고 있어서 함수가 끝나도 소멸이 되지 않는다.


순환 참조중 하나를 weak_ptr로 변경한 코드

```cpp

#include <iostream>
#include <memory>

using namespace std;
class B; 
class A {
public:
    shared_ptr<B> b_ptr;
    ~A() { cout << "A destroyed\n"; }
};

class B {
public:
    weak_ptr<A> a_ptr;
    ~B() { cout << "B destroyed\n"; }
};

int main() {
    auto a = make_shared<A>();
    auto b = make_shared<B>();

    a->b_ptr = b;
    b->a_ptr = a;


    return 0;
}

```
			- a는 자신을 참조하는 포인터가 없으므로 함수가 끝나면 자동으로 소멸한다.
			- b는 a를 관찰을 해서  a가 소멸하면 b 역시 자동으로 관찰이 불가능해진다.
   

>## 언리얼엔진의 메모리 관리

## 가비지 컬렉션 시스템

언리얼 엔진에서 객체들의 메모리 관리를 자동화하기 위해 가비지 컬렉션 시스템을 이용합니다.

가비지 컬렉션은 마크 앤 스윕 알고리즘 방식으로 동작합니다.

이 알고리즘은 주기적으로 실행되며, 더 이상 프로그램에서 사용하지 않는 

`UObject`들을 식별해 메모리에서 제거합니다.

다음과 같은 3단계를 통해 메모리를 관리합니다.

### 1. 루트셋에 포함된 객체를 식별합니다.

루트셋에 있는 객체들은 항상 살아있어야하는 객체들입니다.

### 2. 루트셋 객체와 직간접적으로 상호작용하는 `UObject`를 마크합니다.

이 마크는 해당 객체가 사용중임을 알고리즘에 알려줍니다.

### 3. 이후 마크가 없는 `UObject`들의 메모리를 회수합니다.

이 과정에서 해당 객체의 소멸자가 호출되고 메모리가 반환됩니다.

또한 UObject에는 가비지 컬렉션 동작을 제어하는 다양한 플래그가 존재합니다.

### 1. RF_RootSet

이 플레그가 설정되면 해당 객체는 루트셋의 일부로 관리됩니다.

즉 해당 플레그가 설정된 객체는 가비지 컬렉션 대상이 아닙니다.

AddToRoot()로 설정하고, RemoveFromRoot()를 통해 플래그를 해제할 수 있습니다.

### 2. RF_BeginDestroyed

객체의 BeginDestroy() 함수가 호출되어 있음을 전달합니다.

객체가 메모리에서 해제되기전에 내정된 추가 작업을 수행합니다.

### 3. RF_FinishDestoryed

객체의 FinishDestroy() 함수가 호출되어 있음을 전달합니다.

객체가 추가 작업을 끝냈다는 사실을 전달하므로, 해당 객체의 메모리가 완전히 해제됩니다.

## 언리얼엔진의 리플렉션 시스템

리플렉션은 프로그램이 실행될 때 프로그램 스스로 

자신의 구조와 상태를 검사하고 수정할 수 있는 능력입니다.

언리얼 엔진은 자체적인 리플렉션 시스템을 구축하고 있습니다.

언리얼 엔진 내부에서 동작하는 여러 모듈(가비지 컬렉터, 블루프린트)등은 모두 `UObject` 기반입니다.  

하지만 사용자가 정의한 타입들의 경우 엔진에서 알지 못하므로, 

이를 처리할 수 있도록 타입 정보를 공유해야 합니다. 이를 위한 작업이 리플렉션입니다.

리플렉션의 핵심은 UHT 코드 생성기입니다.

UHT는 C++ 컴파일러가 수행되기 되기 전에 동작합니다.

C++ 코드 내에서 메타 데이터를 얻고,  내부적으로 소스 코드를 생성합니다.

이 동작이 완료된 이후에 C++ 컴파일러가 수행됩니다.

언리얼 엔진에서 핵심 리플렉션 매크로는 다음과 같습니다.

| **매크로** | **리플렉션에서의 목적** | **일반적인 위치** |
| --- | --- | --- |
| UCLASS() | C++ 클래스를 UObject 기반의 리플렉션 시스템에 등록 | 클래스 정의 앞 |
| UPROPERTY() | 멤버 변수를 리플렉션 시스템에 노출 | 멤버 변수 선언 앞 |
| UFUNCTION() | 멤버 함수를 리플렉션 시스템에 노출 | 멤버 함수 선언 앞 |
| USTRUCT() | C++ 구조체를 리플렉션 시스템에 등록 | 구조체 정의 앞 |
| GENERATED_BODY() | UHT가 생성하는 리플렉션 및 엔진 지원 코드를 위한 삽입 지점 | 클래스/구조체 본문 첫 줄 |

내일배움캠프, 언리얼5기, 자원 관리,
