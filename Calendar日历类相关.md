# Calendar日历类相关
```java
 @Test//todo 日历类 搞清楚一些
    public void testDate() throws ParseException {
        Calendar instance = Calendar.getInstance();//使用set
        Calendar instance1 = Calendar.getInstance();//使用setTime

        String date = "2020-12-02 14:12:27";
        instance.set(2020,11,1,14,12,27);//注意此中 月份 只有 0-11 当超过时 会自动添加到 增加时间

        SimpleDateFormat dateFormat = new SimpleDateFormat("yyyy-MM-dd'T'HH:mm:ss.SSS'Z'");

        SimpleDateFormat dateFormat1 = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
        Date parse = dateFormat1.parse(date);
        instance1.setTime(parse);


        System.out.println(instance.getTime());
        System.out.println(dateFormat.format(instance.getTime()));
        System.out.println("=========对比 setTime方法===========");
        System.out.println(instance1.getTime());
        System.out.println(dateFormat.format(instance1.getTime()));

        System.out.println("=========未添加前数据==========================================");
        instance.set(Calendar.DATE,10);
        instance1.set(Calendar.DATE,10);

        System.out.println(instance.getTime());
        System.out.println(dateFormat.format(instance.getTime()));
        System.out.println("=========对比 setTime方法===========");
        System.out.println(instance1.getTime());
        System.out.println(dateFormat.format(instance1.getTime()));
    }
```