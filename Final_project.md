# LIBRERIA
```
Technology not only brings the new things for us
เทคโนโลยีไม่ได้นำพาแต่สิ่งใหม่ ๆ เข้ามาหาเราเสมอไป

สื่อสิ่งพิมพ์กำลังหมดความนิยมเพราะเทคโนโลยีเข้ามามีบทบาทมากขึ้น
มาร่วมเก็บความทรงจำ ร้านหนังสืออิสระที่ใช่ ร้านหนังสือไตล์ที่ชอบ กับ Libreria
```

```
ให้สร้าง Wiki หน้าชื่อว่า Final_project เป็นหน้าหลักสำหรับอธิบายสิ่งต่าง ๆ ดังนี้
- ความสามารถต่าง ๆ ของ app
- การออกแบบหน้าจอ หรือ User Interface ในแต่ละหน้าของ app
- สรุป APIs ที่ใช้งาน ประกอบไปด้วย
 - ชื่อ URL ของ
 - ตัวอย่างของ parameter ต่าง ๆ ที่ส่งไปยัง API
 - ตัวอย่างของ response ของ API
- ใส่ Link ของ VDO สำหรับการนำเสนอผลงาน
- ใส่ Link ของไฟล์ APK
- ชุดการทดสอบว่าผลการทดสอบเป็นอย่างไรบ้าง ?
- Upload app ขึ้น Play Store
```


## ความสามารถต่าง ๆ ของ Libreria
- Login ด้วย Facebook
```
ไม่ต้องยุ่งยากในการจำชื่อหรือ password ใหม่ เพียงคลิกเดียวก็สามารถ Login เข้า Application ได้เลย
```

- Post/Review ร้านหนังสืออิสระที่เราพบเจอได้
```
เก็บบันทึกร้านหนังสืออิสระไว้ ด้วยการเพิ่มร้านหนังสือ(Add) โดยการระบุ
   1. ชื่อร้าน (ภายใน 50 ตัวอักษร)
   2. ความคิดเห็น (ภายใน 280 ตัวอักษร)
   3. พิกัดของร้าน (Add Location)
จากนั้นจะสามารถลบ(Delete) หรือแก้ไข(Edit) ได้ตามใจชอบ โดยสามารถเลือกร้านที่ต้องการแก้ไขได้จากลิสต์ของร้านหนังสืออิสระที่หน้าหลัก(Main Page)
```

- Add Location ร้านหนังสือที่เราพบเจอได้
```
โดยการเลือกพิกัดจาก Google Maps เพื่อปักหมุดสถานที่นั้นไว้ในหน้าเพิ่มรายละเอียด(Add Detail Page) ของร้านหนังสือ
จากนั้นในหน้าโชว์รายละเอียด(Show Detail Page) จะสามารถกดที่รูปภาพแผนที่เพื่อ link ไปยัง Google Maps เพื่อดูระยะทาง เส้นทาง และรายละเอียดต่าง ๆ จากจุดที่เราอยู่และร้านหนังสือที่มาร์คไว้ได้
``` 

- Find Nearby Libreria ค้นหาร้านหนังสือใกล้เคียงที่อยู่ของเราได้
```
เมื่อกดปุ่มค้นหา(Find) ที่หน้าหลัก Application จะแสดงหน้าของ Google Maps ที่ถูกปักหมุดจากร้านหนังสือทั้งหมดในลิสต์
สามารถบอกระยะทาง เส้นทาง และรายละเอียดต่าง ๆ จากจุดที่เราอยู่และร้านหนังสือที่มาร์คไว้ได้
```

- Share Post/Review & Location ของร้านหนังสือไปที่ Application อื่นที่มีอยู่ใน device ของผู้ใช้ได้
```
เมื่อกดปุ่มแชร์(Share) ในหน้าโชว์รายละเอียด จะสามารถแชร์ข้อมูลในหน้านี้ไปสู่ Application อื่นได้
```


## User Interface
```อธิบาย user inter face แต่ละหน้า```


## API
- ตัวอย่างของ parameter ต่าง ๆ ที่ส่งไปยัง API
- ตัวอย่างของ response ของ API

- Facebook API
```java
        loginButton = findViewById(R.id.login_button);
        loginButton.setReadPermissions("email", "public_profile");

        callbackManager = CallbackManager.Factory.create();
        loginButton.registerCallback(callbackManager, new FacebookCallback<LoginResult>() {
            @Override
            public void onSuccess(LoginResult loginResult) {
                String userid = loginResult.getAccessToken().getUserId();

                //Intent to next page when Success to login FB
                Intent intent = new Intent(FrontCover.this, MainActivity.class);
                setResult(999, intent);
                finish();
            }
```


- Google Places API for Android
```java
 /*onActivityReault
    * get data of selected place and show with Text view
    * - address
    * - latitude & longitude*/
    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        if (requestCode == PLACE_PICKER_REQUEST){
            if (resultCode == RESULT_OK){
                Place place = PlacePicker.getPlace(this, data);
                String address = String.format("Place : %s", place.getAddress());
                tvLocation.setText(address);
                String latlngAdd = String.format("%s", place.getLatLng());
                tvLatLng.setText(latlngAdd);
            }
        }
    }
```

- Google Maps Android API
```java
/*Load data from DB and get lat/lng for mark libreria in list
    * Because value of Place Picker getlatlng is String format "(xxx,xxx)"
    * So that split, substring and parseDouble for lat/lng value*/
    private void loadList() {
        new AsyncTask<Void, Void, List<LibreriaInfo>>() {
            @Override
            protected List<LibreriaInfo> doInBackground(Void... voids) {
                List<LibreriaInfo> result = libreriaDB.getLibreriaDAO().findAll();
                return result;
            }

            @Override
            protected void onPostExecute(List<LibreriaInfo> libreriaInfos) {
                MarkerOptions mo = new MarkerOptions();
                for (LibreriaInfo l : libreriaInfos){
                    String strLatLng = l.getLatlng().substring(9);
                    String listLatLng[] = strLatLng.split(",");
                    String lat = listLatLng[0].substring(1);
                    String lng = listLatLng[1].substring(0,listLatLng[1].length()-1);
                    //set new LatLng
                    LatLng latLng = new LatLng(Double.parseDouble(lat), Double.parseDouble(lng));
                    mo.position(latLng);
                    mo.title(l.getName());
                    mo.snippet(l.getLocation());
                    mMap.addMarker(mo);
                }
            }
        }.execute();
    }

ส่งค่า latitude/longitude จาก Database เข้าไปใน Latlng เพื่อเก็บค่าใน MarkerOptions แล้วนำไป mark ที่ Google Maps
LatLng latLng = new LatLng(Double.parseDouble(lat), Double.parseDouble(lng));
mo.position(latLng);
mMap.addMarker(mo);
```

## Link
* VID นำเสนอผล
* ไฟล์ APK

## ผลการทดสอบ
* ชุดการทดสอบว่าผลการทดสอบเป็นอย่างไรบ้าง ?