## K-FRM 서버 접근
2024.9.28 현재 대한민국 IP에서의 접근만 허용되고 있습니다.

## K-FRM 설치
저장소 방식 또는 ZIP 방식으로 플러그인 설치가 가능합니다.  

### 저장소 방식 설치
1. QGIS 상단 메뉴에서 [플러그인]-[플러그인 관리 및 설치]-[설정]으로 이동합니다.  
2. 아래쪽 [플러그인 저장소]에서 [추가]를 선택한 후 이름을 설정하고 URL에 아래 경로를 입력합니다. <br/>
   https://raw.githubusercontent.com/floodmodel/K-FRM/main/plugins.xml

   ![](https://github.com/floodmodel/K-FRM/blob/main/image/K-FRM_figure9.PNG)

3. [확인] 버튼을 누른 후 [모든 저장소 다시 불러오기] 버튼을 눌러 플러그인을 저장소를 Reload 합니다.
4. [설치됨]으로 이동 후 검색 창에 원하는 플러그인의 이름을 검색하고 플러그인을 선택하여 [플러그인 설치]를 진행합니다.

### ZIP 방식 설치
1. 다음 링크에서 원하는 플러그인의 ZIP을 다운로드 받습니다.[**[Link]**](https://github.com/floodmodel/K-FRM/tree/main/k-frm) 
   (ZIP은 각 폴더 안에서 가장 최신 날짜의 파일을 다운로드 받으면 됩니다.)
2. QGIS 상단 메뉴에서 [플러그인]-[플러그인 관리 및 설치]-[ZIP 파일에서 설치]로 이동 후 "ZIP 파일" 경로에 다운로드 받은 플러그인 ZIP의 경로를 입력합니다.

   ![](https://github.com/floodmodel/Plugin_repository_QGIS3.10/blob/main/image/download_as_zip.PNG)

3. [플러그인 설치] 버튼을 눌러 플러그인 설치를 진행합니다. 



## K-FRM 매뉴얼
* K-FRM은 데이터입력에서 결과 출력까지 일련의 절차를 따라 순서대로 운영되어 사용하기 편리하다.
* [**K-FRM 매뉴얼**](https://docs.google.com/document/d/139LenuMMt-1Z9uLYZ91nDyeR7U4vNgO5Q1ug0amY-FU/edit#)에서 프로그램 Install 방법 및 K-CDMS에서 불러들인 DB 및 계산 결과 등에 대한 정보를 확인할 수 있다. 


## 교육용 동영상
* 동영상 : [**[LINK]**](https://www.youtube.com/watch?v=PzIEDj--56g)
* 교육용 Sample Data(침수구역도)는 K-FRM repository의 Reference 에서 다운로드 받을 수 있다. [**[Link]**](https://github.com/floodmodel/K-FRM/blob/main/Reference/K-FRM_%EA%B5%90%EC%9C%A1%EC%9A%A9_Sample_Data_220207.zip) 


## K-FRM 해상도
* K-FRM은 1920*1080 해상도를 기준으로 개발되었습니다. 
* 예를 들어 3000 초월하는 해상도 등에서 플러그인을 실행할 시, 글자나 화면 배율이 크거나 작게 보이는 현상이 발생할 수 있습니다. 
* 그런 경우 아래와 같은 조치를 통해 일시적으로 문제를 해결할 수 있습니다.

1. 문제가 되는 프로그램에서 [우클릭 - 속성] 버튼을 누릅니다.

   ![](https://github.com/floodmodel/K-FRM/blob/main/image/Resoultion_1.png)

2. [호환성] Tab에서 [높은 DPI 설정 변경] 버튼을 클릭합니다. 

   ![](https://github.com/floodmodel/K-FRM/blob/main/image/Resoultion_2.png)

3. [높은 DPI 조정 동작을 재정의합니다]에 체크 표시를 한 후 [시스템(고급)]을 선택합니다. 

   ![](https://github.com/floodmodel/K-FRM/blob/main/image/Resoultion_3.png)

4. 그 후 프로그램을 재 실행한 후 문제가 해결되었는지 확인합니다.

## 입력 홍수지도의 단순화
* 입력 홍수지도를 단순화하면 처리속도를 증가시킬 수 있습니다. 아래 방법 등이 가능합니다.
* QGIS 메뉴에서 도형 단순화 방법 (예시)
  - 라인 또는 폴리곤 타입의 공간객체를 형성하는 버텍스 개수를 줄여 도형을 단순화합니다.
  -  [벡터]→[도형도구]→[단순화]

     ![](https://github.com/floodmodel/K-FRM/blob/main/image/simple.png)

* QGIS 메뉴에서 해상도 조정으로 도형 단순화 방법 (예시)
  -  [래스터]→[변환]→[래스터화(벡터를 래스터로)]    ;   벡터를 래스터화 하는 과정에서 해상도를 크게 입력하여 래스터를 생성

     ![](https://github.com/floodmodel/K-FRM/blob/main/image/vectortoraster_2.png)

  -  [래스터]→[변환]→[폴리곤화(래스터를 벡터로)]  

     ![](https://github.com/floodmodel/K-FRM/blob/main/image/rastertovector.png)

   -  [벡터]→[지리정보처리도구]→[디졸브]     

      ![](https://github.com/floodmodel/K-FRM/blob/main/image/dissolve.png)

|원본 데이터(1.7MB)|해상도 조정후 디졸브한 경우(56KB)|원본 벡터를 바로 디졸브한 경우(181KB)|
|:---:|:---:|:---:|
|![](https://github.com/floodmodel/K-FRM/blob/main/image/original.png)|![](https://github.com/floodmodel/K-FRM/blob/main/image/1_simple_result.png)|![](https://github.com/floodmodel/K-FRM/blob/main/image/2_simple_result.png)|

