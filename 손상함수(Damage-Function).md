
> _**K-FRM에서 사용되는 손상함수별 특성**_
* 사유자산에 대한 손상함수에 대한 자세한 내용은 [**기술보고서(행안부, 2019)**](https://drive.google.com/file/d/1WJD5F5_i83dh0Tuh4USfsQqhgcN_mQP9/view)를 참조하기 바랍니다.



## 건물피해 손상함수
* 건물피해 평가체계
  - 분석단위 : 건물객체(object : site specific data> -> 건물 세부정보를 토대로 개별 건물 분석
  - 자산가치 : 감가상각 고려
  - 손상함수 : 직접개발(피해조사자료, 전문가의견, 보험회사 Claim 자료 활용), 침수심(m)-손상률(%) 관계
* 분석절차
  - 건물 인벤토리(shp)와 침수구역도 간의 공간분석을 통해 건물의 침수심(m)을 결정하고, 손상함수(침수심-손상률 관계)로 부터 결정한 손상률(%)과 자산가치(원)을 곱하여 피해액 결정 <br/>

![](https://github.com/floodmodel/K-FRM/blob/main/image/K-FRM_figure3.PNG)

## 차량피해 손상함수
* 차량피해 분석과정
  - 차량 인벤토리(shp)와 침수구역도(shp)간의 공간분석을 통해 침수심 구간별 침수편입률(%)을 결정하고, 손상함수(침수심-손상률 관계)로 부터 해당 침수심에서의 손상률(%)을 자산가치에 곱하여 차량피해액 결정
* 침수편입률(inundated rate)
  - 중첩분석을 통해 생성되는 특정 침수심 구간 구역의 면적과 해당 집계구 면적간의 비율
  - 집계구별 차량 가치를 중첩분석 후 생성되는 구역에 대한 자산가치로 배분하기 위해 사용되는 개념
![](https://github.com/floodmodel/K-FRM/blob/main/image/K-FRM_figure4.PNG)


## 농작물피해 손상함수
* 농작물 피해항목의 정의
  - 생산비 피해 : 경작시작부터 피해발생까지 투입된 "생산비의 매몰(회수불가)로 인한 피해"
  - 손수익 피해 : 피해발생에 따른 "기대순수익 하락에 따른 피해"
  - 순수익 = 조수입(총수입) - 생산비
![](https://github.com/floodmodel/K-FRM/blob/main/image/K-FRM_figure5.PNG)
* 농작물 피해액 산정식(일정 침수구역내, 특정 작물)
![](https://github.com/floodmodel/K-FRM/blob/main/image/K-FRM_figure6_3.PNG) 


## 인명/이재민피해 손상함수
* 평가체계
  - 분석단위 : 집계구(surface)단위 -> 집계구 내 거주하는 인구수 정보 활용
  - 침수구역에 편입된 노출위험인구를 대상으로 분석
  - 노출위험인구(PAR, Population At Risk) : 지리적으로 침수구역 내 노출된 인구
  - 인구계층 구분 : 일반계층(5-64세), 취약계층(0-4세, 65세 이상)
  - 침수심 구간(0-1m, 1m 이상)과 인구계층을 고려한 "인명/이재민피해 발생확률" 결정
* 인구 인벤토리 DB 구조
  - 활용자료 : 인구총조사(인구센서스)
  - 인명피해, 이재민 피해 분석에 동일하게 활용
![](https://github.com/floodmodel/K-FRM/blob/main/image/K-FRM_figure6.PNG)

* 평가절차

![](https://github.com/floodmodel/K-FRM/blob/main/image/K-FRM_figure6_4.PNG)





