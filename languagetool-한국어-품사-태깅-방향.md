## languagetool의 품사 태깅

languagetool에서 문법 검사를 하기 전단계의 작업인 품사 태깅은 morfologik이라는 (https://github.com/morfologik/) 소프트웨어를 사용한다. org.languagetool.tagging.BaseTagger 클래스에서 구현한다.

언어별 품사태깅 기능은 독일어를 예로 들면,

- org.languagetool.tagging.Tagger (interface)
- org.languagetool.tagging.BaseTagger (implements Tagger)
- org.languagetool.tagging.de.GermanTagger (extends BaseTagger)

이렇게 Tagger 인터페이스만 구현하면 되지만 지금까지 langaugetool에 들어 있는 모든 언어의 품사 태깅이 morfologik을 활용한 BaseTagger를 활용한다. 이 프레임워크에 맞추는 건 장단점이 있다.

장점
- languagetool의 다른 언어가 모두 사용하고 있으므로 이 프레임워크에 맞추면 비교적 작은 노력으로 잘 메인테인될 수 있다.

단점
- 새롭게 morfologik 기반 사전을 만드는 부담이 있다.
- morfologik의 기능 한계로 한국어 구현이 만족스럽지 못할 수도 있다.

## morfologik 사전 만들기

다른 언어들을 보면 morfologik 사전은 hunspell 사전을 처리해서 만들어져 있다. 단 hunspell 사전 내에 품사나 형태소 정보가 제대로 들어 있어야 하는데 한국어 hunspell 사전인 hunspell-dict-ko는 현재 그렇지 않다. hunspell-dict-ko에서  이쪽을 발전시켜야 가능해 보인다.

## 다른 한국어 품사 태깅

기능과 라이선스를 보면 사용 가능한 오픈소스 한국어 품사 태깅 소프트웨어는 다음으로 압축된다.

- mecab-ko (https://bitbucket.org/eunjeon/mecab-ko), APL
- 한나눔 (http://semanticweb.kaist.ac.kr/home/index.php/HanNanum), GPLv3

한나눔 쪽이 자바로 작성되어 languagetool에 통합이 더 용이하다. 반면 라이선스는 GPL 버전3이라 LGPL 버전2.1인 languagetool보다 제한이 강해 languagetool에 같이 사용하기 어렵다.

## 가능한 구현 방향

결론적으로 가능한 방향은,

1. 기존 hunspell-dict-ko 사전을 발전시키고 처리해 morfologik용 사전을 만든다. 또는,
2. BaseTagger를 사용하지 않고 Tagger 인터페이스에 직접 다른 한국어 품사 태깅 소프트웨어를 붙인다.

무엇보다도 라이선스 문제 때문에 1번의 방향이 바람직해 보이지만 충분히 작업할 수 있는지 및 morfologik의 기능이 한국어 구현에 제한이 되지 않는지 조사할 필요가 있다.

