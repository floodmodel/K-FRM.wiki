## K-FRM 소개
* K-FRM (Korean-Flood Risk assessment Model)은 "능동형 하천정보 운영을 통한 다차원 하천관리체계 구축 및 활용기술 개발(국토부, '16-'22)을 통해 개발중이다.
* K-FRM에 사용중인 손상함수(Damage Function)는 "풍수해 직간접 피해를 고려한 피해산정 및 예측 기술(행안부,'15-'19)을 통해 개발되었습니다.
* K-FRM은 정량적 위험도 평가(Quantitative Risk Assessment)를 구현하기 위한 툴이다.(초록색)
   ![](https://github.com/floodmodel/K-FRM/blob/main/image/Risk_figure1_1.PNG)
   - World Bank(2015)의 "Carabbean handbook on Risk Management" 에서는 위험도 평가 방법을 정량적 접근법(Quantitative approaches)과 정성적 접근법(Qualitative approaches)으로 구분하여 제시하고 있다.



* K-FRM은 국내에서 정량적 홍수위험도 평가를 위해 행안부('15-'19)과제에서 개발된 "사유자산(건물,차량,인구,농업) 홍수피해추정기법"과 함께 공공자산 홍수피해추정기법을 활용하고 있다.
* K-FRM은 QGIS3.10 plug-in 으로 구동되는 PC용 stand-alone 프로그램이다.
    - HAZUS-MH(미국), RiskScape(뉴질랜드) 모델 등을 참고하여 개발되었다.  
* K-FRM은 중앙관리하에 운영([**K-CDMS**](https://github.com/floodmodel/K-CDMS/wiki))되는 데이터를 이용하여 국내에서 정량적 홍수위험도 평가를 가능하게 한다.
* K-FRM에 사용되는  Inventory DB에 대한 정보 및 Data는 [**K-CDMS 사이트**](https://github.com/floodmodel/K-CDMS/wiki) 에서 제공 중 이다. 
![](https://github.com/floodmodel/K-FRM/blob/main/image/K-FRM_figure1.PNG)


## 홍수위험 정량화 방법 개발
* K-FRM은 침수구역내에 포함된 사유자산과 공공자산에 대해 개발된 홍수피해추정기법을 이용하여 홍수위험을 금전적(계량적) 형태로 표현한다.
* 기존 다차원법(2004)의 문제점을 개선하고, 보다 정밀도 높은 홍수위험도 정량화 방법을 제공하기 위해 개발되었다.
* 국내에서 수집된 홍수피해자료 및 손해보험 자료 등을 이용하여 피해목적물별 손상함수를 개발하고, 아래와 같은 개념으로 정량적 손실규모를 계산한다.
![](https://github.com/floodmodel/K-FRM/blob/main/image/K-FRM_figure2.PNG)


## K-FRM 매개변수(Parameter)
* K-FRM에서 피해액 계산을 위해 사용되는 [**손상함수 및 부가적인 정보**](https://github.com/floodmodel/K-CDMS/tree/main/Damage%20function)들에 대한 자료(.CSV)를 제공하고 있다.


## [참고]기존 홍수위험정량화방법
* 원단위법 (1993)
  - 농경지피해액, 공공시설물피해액, 기타피해액, 간접피해액 등을 사업지구 농산물피해액을 기준으로 산정
* 개선법 (2001)
  - 인명피해, 이재민피해, 농작물피해액은 간편법(1993)에서의 원단위법 활용
  - 건물피해액, 농경지피해액, 공공시설피해액, 기타피해액은 재해연보(행정안전부)를 근거로 5개로 구분한 도시유형별 침수면적(ha)-피해액(원) 관계식을 이용하여 산정(회귀분석법)
* 다차원법 (2004)
  - 예상피해지역의 일반자산(주거,산업,농업)가치를 기준으로 침수구역 내 침수깊이(m)에 따라 피해율(%)을 적용하여 홍수피해액을 산정하는 방법
![](https://github.com/floodmodel/K-FRM/blob/main/image/K-FRM_figure7.PNG)


## K-FRM Plugin 설치
저장소 방식 또는 ZIP 방식으로 플러그인 설치가 가능합니다.  

### 저장소 방식 설치
1. QGIS 상단 메뉴에서 [플러그인]-[플러그인 관리 및 설치]-[설정]으로 이동 후 추가 버튼을 누릅니다.
2. 이름을 작성 후 URL에 아래 경로를 입력합니다. <br/>
   https://raw.githubusercontent.com/floodmodel/Plugin_repository_QGIS3.10/main/plugins.xml

   ![](https://github.com/floodmodel/Plugin_repository_QGIS3.10/blob/main/image/QGIS_Plugin_connect.png)

3. [확인] 버튼을 누른 후 [모든 저장소 다시 불러오기] 버튼을 눌러 플러그인을 저장소를 Reload 합니다.
4. [설치됨]으로 이동 후 검색 창에 원하는 플러그인의 이름을 검색하고 플러그인을 선택하여 다운로드를 진행합니다.

### ZIP 방식 설치
1. 다음 링크에서 원하는 플러그인의 ZIP을 다운로드 받습니다.[**[Link]**](https://github.com/floodmodel/Plugin_repository_QGIS3.10) 
   (ZIP은 각 폴더 안에서 가장 최신 날짜의 파일을 다운로드 받으면 됩니다.)
2. QGIS 상단 메뉴에서 [플러그인]-[플러그인 관리 및 설치]-[ZIP 파일에서 설치]로 이동 후 "ZIP 파일" 경로에 다운로드 받은 플러그인 ZIP의 경로를 입력합니다.

   ![](https://github.com/floodmodel/Plugin_repository_QGIS3.10/blob/main/image/download_as_zip.PNG)

3. [플러그인 설치] 버튼을 눌러 플러그인 설치를 진행합니다. 






## 감사의 글  
  * 본 사이트는 국토교통부/국토교통과학기술진흥원의 지원으로 구축되었습니다(과제번호 21AWMP-B121100-06).





