- 작성자: 양사무엘
- 작성일: 2026-11-18

# FString

기존 문자열 인코딩 방식에는 ASCII, EUC-KR 등 다양한 방식이 있고 이러한 방식들은 게임 개발의 유지보수에 큰 영향을 미친다.

## 언리얼의 문자열 인코딩 방식

언리얼은 내부적으로 UTF-16 방식을 채택한다. 파일을 읽을때도 UTF-16 방식을 기본으로 읽어들인다.

단 소스코드의 경우에는 아니다. 컴파일 에러가 날 수 있으므로 가급적 영문으로 작성하자.

## TEXT() 매크로

UTF-16을 위한 문자열을 생성할 때 언리얼은 TEXT() 매크로를 제공한다.

## FName과 FText

FString은 FName과 FText로 변환해서 사용이 가능하다.

### FName

에셋 관리를 위한 문자열 클래스.

사람은 문자열로 에셋을 관리하는게 직관적이다. 그러나 문자열을 그대로 사용하면 연산량이 늘어나기에 문자열로 관리하되, 내부적으로는 해시값으로 변환해주는 게 FName 클래스이다.

### FText

다국어 지원을 위한 문자열 클래스이다. UI에서 자주 사용한다.

키-값 쌍처럼 FText는 키처럼 동작한다. 별도의 문자열 테이블 정보가 요구된다.

게임 빌드시에 자동으로 다양한 국가별 언어로 변환된다. => Localization

## FName 구조와 활용 및 생성

언리얼은 FName과 관련된 전역 Pool 자료구조를 가지고 있다. 문자열이 들어오면 해시 값을 만들고, 해당 해시 값이 키 역할을 해서 FName에 저장한다.

FName 값에 저장된 키를 사용해서 전역 Pool에서 원하는 자료를 검색해 보관한다.

생성자에 문자열 정보를 넣으면 전역 Pool을 조사해서 적당한 키로 변환하는 작업을 수반한다. \
즉, FindOrAdd 작업이 진행된다. 결국 FName은 Key와 Value쌍이고, 전역 Pool에는 기존의 FName들이 들어 있다.



```Cpp 실습내용
TCHAR ArrayOfChar[] = TEXT("Hello, Unreal!");
// UTF-16 인코딩의 문자열을 저장하기 위한 언리얼 표준 문자 자료형이 TCHAR.
// TCHAR 문자열을 생성하기 위해 TEXT() 매크로를 활용.

FString String0 = ArrayOfChar;
// 문자열을 좀 더 자유롭게 조작하고 싶다면 TCHAR 배열 대신 FString 자료형을 사용하면 됨
// TCHAR 배열을 Wrapping한 헬퍼 클래스가 FString.
FString String1 = FString(TEXT("Hello, Unreal!"));
// String0과 String1은 같음.
UE_LOG(LogTemp, Log, TEXT("String1 : %s"), *String1);
// FString에 Asterisk(*)를 붙혀줘야 TCHAR 배열이 반환됨.

const TCHAR* PtrToChar = *String1;
TCHAR* RawPtrToTChar = String1.GetCharArray().GetData();

if (String1.Contains(TEXT("Unreal"), ESearchCase::IgnoreCase) == true)
{
    int32 Index = String1.Find(TEXT("Unreal"), ESearchCase::IgnoreCase);
    FString FoundedString = String1.Mid(Index);
    // "unreal" 문자열이 시작되는 곳에서부터 마지막까지 자름.
    UE_LOG(LogTemp, Log, TEXT("Fouded string: %s"), *FoundedString);
}

int32 IntValue = 7;
float FloatValue = 3.141592f;

FString StringWithNumbers = FString::Printf(TEXT("int32: %d and float: %f"), IntValue, FloatValue);
UE_LOG(LogTemp, Log, TEXT("StringWithNumber: %s"), *StringWithNumbers);

FString IntString = FString::FromInt(IntValue);
UE_LOG(LogTemp, Log, TEXT("IntString: %s"), *IntString);

FString FloatString = FString::SanitizeFloat(FloatValue);
UE_LOG(LogTemp, Log, TEXT("FloatString: %s"), *FloatString);

int32 IntValueFromString = FCString::Atoi(*IntString);
UE_LOG(LogTemp, Log, TEXT("IntValueFromString: %d"), IntValueFromString);

float FloatValueFromString = FCString::Atof(*FloatString);
UE_LOG(LogTemp, Log, TEXT("FloatValueFromString: %f"), FloatValueFromString);
```
