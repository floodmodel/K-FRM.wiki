## K-FRM(Korean Flood Risk Model)
* K-FRM (Korean-Flood Risk assessment Model)은 "능동형 하천정보 운영을 통한 다차원 하천관리체계 구축 및 활용기술 개발(국토부, '16-'22)을 통해 개발중이다.
* K-FRM에 사용중인 손상함수(Damage Function)는 "풍수해 직간접 피해를 고려한 피해산정 및 예측 기술(행안부,'15-'19)을 통해 개발되었습니다.
* K-FRM은 국내에서 정량적 홍수위험도 평가를 위해 행안부('15-'19)과제에서 개발된 "사유자산(건물,차량,인구,농업) 홍수피해추정기법"과 함께 공공자산 홍수피해추정기법을 활용한 분석 툴이다.
* K-FRM은 QGIS3.10 plug-in 으로 구동되는 PC용 stand-alone 프로그램이다.
* 미국에서 사용중인 Hazus-Flood 모델을 참고하여 개발되었다.  
* K-FRM은 중앙관리하에 운영([**K-CDMS**](https://github.com/floodmodel/K-CDMS/wiki))되는 데이터를 이용하여 국내에서 정량적 홍수위험도 평가를 가능하게 한다.
* K-FRM에 사용되는  Inventory DB에 대한 정보 및 Data는 [**K-CDMS 사이트**](https://github.com/floodmodel/K-CDMS/wiki) 에서 제공 중 이다. 
![](https://github.com/floodmodel/K-FRM/blob/main/image/K-FRM_figure1.PNG)


## 홍수위험(홍수피해) 정량화 방법
* K-FRM은 침수구역내에 포함된 사유자산과 공공자산에 대해 개발된 홍수피해추정기법을 이용하여 홍수위험을 금전적(계량적) 형태로 표현한다.
* 기존 다차원법(2004)의 문제점을 개선하고, 보다 정밀도 높은 홍수위험도 정량화 방법을 제공하기 위해 개발되었다.
* 국내에서 수집된 홍수피해자료 및 손해보험 자료 등을 이용하여 피해목적물별 손상함수를 개발하고, 아래와 같이 개념으로 정량적 손실규모를 계산한다.
![](https://github.com/floodmodel/K-FRM/blob/main/image/K-FRM_figure2.PNG)
 

## 다운로드
* QGIS plug-in : K-FRM Integrated version <br/>
  https://github.com/floodmodel/K-FRM/tree/main/k-frm 에서 다운로드

* QGIS plug-in : Inventory Tool <br/>
  https://github.com/floodmodel/K-FRM/tree/main/build_inventory 에서 다운로드
