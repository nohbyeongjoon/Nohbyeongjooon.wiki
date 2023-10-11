저는 부산토박이였지만 부산에 온천이 있다는 것을 대학교에 와서 알게되었습니다. 그래서 부산시에 온천 갯수가 얼마나 있는지 궁금하여 이와 관련해 QGIS 과제에 적용해볼려고 하였습니다.

1. 국가정보공간포털에 들어가서 오픈 마켓에서 행정구역 시군구 경계를 들어가 부산지역 전체 행정군이 나눠진 SHAPE파일을 다운받았습니다.
![image](https://github.com/nohbyeongjoon/Nohbyeongjooon/assets/144186605/0b951f1e-c3fe-4a3c-bda7-4542bcbead55)

2. 레이어에 위 SHAPE파일을 추가한 후 구글 위경도가 없는 GOOGLE SATELLITE을 불러왔습니다.
![image](https://github.com/nohbyeongjoon/Nohbyeongjooon/assets/144186605/bd04cee3-5715-4837-8d0c-7d3a48498f47)

3. 부산시가 운영하는 공공데이터 포털에 들어가 온천의 위치가 포함된 CSV자료를 다운받습니다.
![image](https://github.com/nohbyeongjoon/Nohbyeongjooon/assets/144186605/2060629f-cd54-4460-bd6a-a20a45f2f6e3)
 
4. 위 CSV파일을 레이어 상단에 추가해줍니다. 그리고
![image](https://github.com/nohbyeongjoon/Nohbyeongjooon/assets/144186605/7ff3d880-915a-42dc-99f9-017a40d4c07d)
![image](https://github.com/nohbyeongjoon/Nohbyeongjooon/assets/144186605/0c06d022-5f97-4ced-b616-ae7daa5f3586)


5. CSV파일과 SHAPE파일을 벡터 조인(결합)을 해주었습니다.
![image](https://github.com/nohbyeongjoon/Nohbyeongjooon/assets/144186605/2dfbc467-ea55-4d51-948f-95a12cf95cfa)
![image](https://github.com/nohbyeongjoon/Nohbyeongjooon/assets/144186605/63a62fbf-c1d0-4fb4-9657-77370f30e8ee)

6. 지오레퍼런싱을 하기위해 부산시 행정구가 다 나와있는 지오레퍼렌서용 사진을 찾습니다.
![image](https://github.com/nohbyeongjoon/Nohbyeongjooon/assets/144186605/dd0e9431-6c92-49f7-b6c2-acc2c1783729)

7. 지리 참조자를 이용하여 지오레퍼런싱을 해줍니다. 그리고 10개의 점을 찍어 레퍼런싱을 해줍니다.
![image](https://github.com/nohbyeongjoon/Nohbyeongjooon/assets/144186605/9b94f81f-6b97-4bd5-9b7e-3cff7cbbc6b6)
![image](https://github.com/nohbyeongjoon/Nohbyeongjooon/assets/144186605/fb4f8241-7e91-4b87-8bb9-29245a7e6e11)

8. 이 과정을 끝낸후 레이어에 추가해줍니다. 지오 레퍼런싱이 완료된 모습입니다.
![image](https://github.com/nohbyeongjoon/Nohbyeongjooon/assets/144186605/5a1209f1-e7e9-462d-b2ca-f3b6b472d400)

위와같이 부산시의 온천 갯수 현황을 파악할 수 있습니다. 하지만 지오레퍼런싱이 정밀하게 되지는 않았습니다. 아무래도 gcp를 직접 지정하는 과정에서의 오차, 데이터 자체의 오차때문에 이런 일이 벌어진 것 같습니다.



