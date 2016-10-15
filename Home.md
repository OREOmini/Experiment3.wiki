## 实验三 Intent、Bundle 的使用和 ListView 的应用

#### 实验目的

1. 复习事件处理 
2. 学习 Intent、Bundle 在 Activity 跳转中的应用
3. 学习 ListView 以及各类适配器的用法



#### 实验内容

先创建一个**ListView的模板样式**，然后再填数据进去，里面包含一个显示首字母的button，和一个显示名字的TextView

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="horizontal"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    >
    <Button
        android:id="@+id/initial"
        android:text="A"
        android:textColor="@color/white"
        android:textSize="12pt"
        android:layout_width="50dp"
        android:layout_height="50dp"
        android:layout_margin="20dp"
        android:background="@drawable/item_image"/>
    <TextView
        android:id="@+id/name"
        android:text="Name"
        android:textColor="@color/black"
        android:textSize="12pt"
        android:gravity="center_vertical"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />
</LinearLayout>
```

这里画圆圈还是用了drawable的shape

```xml
<?xml version="1.0" encoding="utf-8"?>
<shape xmlns:android="http://schemas.android.com/apk/res/android">
    <solid
        android:color="#3F51B5"/>

    <corners
        android:radius="30dp"/>
</shape>
```

效果预览

 ![屏幕快照 2016-10-13 下午3.53.02](![sad](/Users/wangyunwen/Desktop/ScreenShoot/屏幕快照 2016-10-13 下午3.53.02.png))

**使用一个Contact类来封装联系人信息**

```java
public class Contact {
    private String name;
    private String phoneNum;
    private String location;
    private String category;
    private String backgroundColor;

    public Contact(String n, String pn, String c, String l, String bc) {
        name = n;
        phoneNum = pn;
        category = c;
        location = l;
        backgroundColor = bc;
    }

    String getName() {
        return name;
    }
    String getPhoneNum() {
        return phoneNum;
    }
    String getCategory() {
        return category;
    }
    String getLocation() {
        return location;
    }
    String getBackgroundColor() {
        return backgroundColor;
    }
}
```

我们用一个list来**储存联系人的信息**，先把已有的数据填进去

```java
private void putData() {
        list.add(new Contact("Aaron","17715523654","手机","江苏苏州电信","BB4C3B"));
        list.add(new Contact("Elvis","18825653224","手机","广东揭阳移动","c48d30"));
        list.add(new Contact("David","15052116654","手机","江苏无锡移动","4469b0"));
        list.add(new Contact("Edwin","18854211875","手机","山东青岛移动","20A17B"));
        list.add(new Contact("Frank","13955188541","手机","安徽合肥移动","BB4C3B"));
        list.add(new Contact("Joshua","13621574410","手机","江苏苏州移动","c48d30"));
        list.add(new Contact("Ivan","15684122771","手机","山东烟台联通","4469b0"));
        list.add(new Contact("Mark","17765213579","手机","广东珠海电信","20A17B"));
        list.add(new Contact("Joseph","13315466578","手机","河北石家庄电信","BB4C3B"));
        list.add(new Contact("Phoebe","17895466428","手机","山东东营移动","c48d30"));
    }
```



在这里是用了**拓展知识中的自定义Adapter**，重写了BaseAdapter来配置列表

```java
public class MyAdapter extends BaseAdapter {
    private List<Contact> list;
    private Context context;

    public MyAdapter(Context context, List<Contact> list) {
        this.context = context;
        this.list = list;
    }
    @Override
    public int getCount() {
        if(list == null)
            return 0;
        else
            return list.size();
    }

    @Override
    public Contact getItem(int i) {
        if(list == null)
            return null;
        else
            return list.get(i);
    }

    @Override
    public long getItemId(int i) {
        return i;
    }

    @Override
    public View getView(int i, View view, ViewGroup viewGroup) {
        View convertView;
        ViewHolder viewHolder;

        if(view == null) {
            convertView = LayoutInflater.from(context).inflate(R.layout.item, null);
            viewHolder = new ViewHolder();
            viewHolder.initial = (Button) convertView.findViewById(R.id.initial);
            viewHolder.name = (TextView) convertView.findViewById(R.id.name);
            convertView.setTag(viewHolder);
        } else {
            convertView = view;
            viewHolder = (ViewHolder) convertView.getTag();
        }
        viewHolder.initial.setText(list.get(i).getName().substring(0, 1));
        viewHolder.name.setText(list.get(i).getName());

        return convertView;
    }
    private class ViewHolder {
        public Button initial;
        public TextView name;
    }
}
```

再重写onCreate函数，**设置成自定义的适配器**

```java
protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        putData();

        ListView contact_list = (ListView) findViewById(R.id.contact_list);
        MyAdapter myAdapter = new MyAdapter(this, list);
        contact_list.setAdapter(myAdapter);
    }
```



接下来先做**显示联系人界面**，因为开始要占三分之一，所以用的是线性布局，然后设置权重1：2（有点问题）

在这里对星号用到了

```
android:layout_alignParentRight="true"
android:layout_alignParentBottom="true"
```

使得在父界面的右下方

 ![屏幕快照 2016-10-13 下午9.15.22](/Users/wangyunwen/Desktop/ScreenShoot/屏幕快照 2016-10-13 下午9.15.22.png)

有手机号那一栏布局比较复杂，也用的是RelativeLayout,还用到了layout_toRightOf，layout_below等参数，来灵活的分配每个参数的位置

```xml
<TextView
                    android:text="广东广州联通"
                    android:id="@+id/location"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:layout_toRightOf="@+id/category"
                    android:layout_below="@+id/phoneNum"
                    android:textColor="@color/grey"
                    style="@style/phoneNumFont"/>
```

 ![屏幕快照 2016-10-13 下午9.18.33](/Users/wangyunwen/Desktop/ScreenShoot/屏幕快照 2016-10-13 下午9.18.33.png)

分割线是定义了一个style，然后用LinearLayout调用，下面是定义的style

```xml
<style name="common_horizontal_division_line_style">
        <item name="android:layout_width">match_parent</item>
        <item name="android:layout_marginLeft">10dp</item>
        <item name="android:layout_marginRight">10dp</item>
        <item name="android:layout_height">0.5dp</item>
        <item name="android:orientation">horizontal</item>
        <item name="android:background">@color/grey</item>
```

**用SimpleAdapter来实现下面的一个ListView**

```java
ListView info_list = (ListView) findViewById(R.id.info_list);
List<Map<String, Object>> data = new ArrayList<>();
String[] info_string = new String[]{"编辑联系人","分享联系人", "加入黑名单", "删除联系人"};
for(int i = 0; i < 4; i++) {
    Map<String, Object> temp = new LinkedHashMap<>();
    temp.put("text2",info_string[i]);
    data.add(temp);
}
SimpleAdapter simpleAdapter = new SimpleAdapter(this, data, R.layout.contact_item,
        new String[] {"text2"}, new int[]{R.id.text2});
info_list.setAdapter(simpleAdapter);
```



最终的效果

 ![屏幕快照 2016-10-13 下午9.20.43](/Users/wangyunwen/Desktop/ScreenShoot/屏幕快照 2016-10-13 下午9.20.43.png)



**传递联系人的信息，使之显示在界面上**，用bundle在mainActivity里面封装所有的信息，然后传递到info里面使用

mainActivity.java

> 颜色要加上#使之能parse成Color类

```java
contact_list.setOnItemClickListener(new AdapterView.OnItemClickListener() {
    @Override
    public void onItemClick(AdapterView<?> parent, View view, int position, long id) {
        Intent intent = new Intent(MainActivity.this, info.class);
        Bundle bundle = new Bundle();
        Contact c = list.get(position);
        bundle.putString("name", c.getName());
        bundle.putString("phoneNum", c.getPhoneNum());
        bundle.putString("location", c.getLocation());
        bundle.putString("category", c.getCategory());
        bundle.putString("bg", "#"+c.getBackgroundColor());
        intent.putExtras(bundle);
        startActivity(intent);
    }
});
```

info.java

```java
Intent intent = this.getIntent();
Bundle bundle = (Bundle) intent.getExtras();

RelativeLayout head_bar = (RelativeLayout) findViewById(R.id.head_bar);
TextView name = (TextView) findViewById(R.id.name);
TextView phoneNum = (TextView) findViewById(R.id.phoneNum);
TextView category = (TextView) findViewById(R.id.category);
TextView location = (TextView) findViewById(R.id.location);

name.setText(bundle.getString("name"));
phoneNum.setText(bundle.getString("phoneNum"));
category.setText(bundle.getString("category"));
location.setText(bundle.getString("location"));
head_bar.setBackgroundColor(Color.parseColor(bundle.getString("bg")));
```

**设置收藏星号的点击，使之能点击切换**

```java
final ImageButton star = (ImageButton) findViewById(R.id.star);
ImageButton back = (ImageButton) findViewById(R.id.back);

star.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        if(!clicked) {
            clicked = true;
            star.setImageResource(R.drawable.full_star);
        } else {
            clicked = false;
            star.setImageResource(R.drawable.empty_star);
        }
    }
});
```

**实现联系人按钮的返回按钮回到主界面**

这里应该直接使用finish，而不是页面的跳转，不然要重新启动一次list。又重新载入，刚刚删除的就又出现了

```java
back.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                finish();
            }
        });
```

**联系人的删除**

```
contact_list.setOnItemLongClickListener(new AdapterView.OnItemLongClickListener() {
    @Override
    public boolean onItemLongClick(AdapterView<?> parent, View view, final int position, long id) {
        Context context = view.getContext();
        Dialog delete_contact = new AlertDialog.Builder(context).
                setTitle("删除联系人").
                setMessage("确定删除联系人"+list.get(position).getName()).
                setNegativeButton("取消", new DialogInterface.OnClickListener() {
                    @Override
                    public void onClick(DialogInterface dialog, int which) {
                    }
                }).
                setPositiveButton("确定", new DialogInterface.OnClickListener() {
                    @Override
                    public void onClick(DialogInterface dialog, int which) {
                        list.remove(position);
                        Context context = getApplicationContext();
                        //View rootView = LayoutInflater.from(context).inflate(R.layout.activity_info,null);
                        MyAdapter myAdapter1 = new MyAdapter(context, list);
                        contact_list.setAdapter(myAdapter1);
                    }
                }).
                create();
        delete_contact.show();
        return true;
    }
});
```



#### 实验总结

* 在重写getView()方法的时候，用到了LayoutInflater

> convertView = LayoutInflater.from(context).inflate(R.layout.item, null);

它的作用类似于findViewById()。不同点是LayoutInflater是用来找res/layout/下的xml布局文件，并且实例化；而findViewById()是找xml布局文件下的具体widget控件(如Button、TextView等)。
具体作用：

1. 对于一个没有被载入或者想要动态载入的界面，都需要使用LayoutInflater.inflate()来载入；
2. 对于一个已经载入的界面，就可以使用Activiyt.findViewById()方法来获得其中的界面元素。

LayoutInflater 是一个抽象类，在文档中如下声明：public abstract class LayoutInflater extends Object
获得 LayoutInflater 实例的三种方式

1. LayoutInflater inflater = getLayoutInflater();//调用Activity的getLayoutInflater() 
2. LayoutInflater inflater = LayoutInflater.from(context);  
3. LayoutInflater inflater =  (LayoutInflater)context.getSystemService(Context.LAYOUT_INFLATER_SERVICE);



* 实现分割线的方法（http://dwtedx.com/itshare_466.html）

1、水平分割线Style

```xml
<style name="common_horizontal_division_line_style">
<item name="android:layout_width">match_parent</item>
<item name="android:layout_height">0.5dp</item>
<item name="android:orientation">horizontal</item>
<item name="android:background">#dddddd</item></style>
```

2、垂直分割线
```xml
<style name="common_vertical_division_line_style">
<item name="android:layout_width">0.5dp</item>
<item name="android:layout_height">match_parent</item>
<item name="android:background">#dddddd</item></style>
```
3、使用LinearLayout调用

```xml
<LinearLayout style="@style/common_horizontal_division_line_style" />
```



* 在线性布局实现三分之一的时候，开始设置的height都是wrap_content，weight为2：1，但是要设置最下方的名字和收藏星号，就出现问题，就会整个页面都是名字的那一个块；所以后来都改成android:layout_height="match_parent"，weight就要变成1：2才能实现三分之一的效果，不知道为什么

  ​

* 在设置contact_list.setOnItemClickListener之后一直无法实现点击，怎么点都不会有反应，查了一下http://www.cnblogs.com/xilinch/archive/2012/11/07/2759265.html这篇博客很清楚的说明了原因——因为子项目里面有button等获取了ListView里面item的焦点，所以要做的是：

  * 在ListView里面添加一下句子，旨在设定后代获得焦点的能力为false

    ```
    android:descendantFocusability="blocksDescendants">
    ```

  * 在item里面设置能否获得焦点，设置为不能

    ```
    android:focusable="false"
    ```

* 在intent传递数据的时候，本来想用bundle.putSerializable("contact", list.get(position));来直接传递一个contact类，然后在连接人界面调用intent.getSerializableExtra("contact");

  info.java

  ```java
  Intent intent = this.getIntent();
  Contact contact = (Contact) intent.getSerializableExtra("contact");
  ```

  main_activity.java

  ```xml
  Intent intent = new Intent(MainActivity.this, info.class);
  Bundle bundle = new Bundle();
  bundle.putSerializable("contact", list.get(position));
  startActivity(intent);
  ```

  Contact.java

  ```java
  public class Contact implements Serializable {
      private String name;
  ...
  ```

  但是在info里面得到的contact一直是个null，不知道该怎么换，所以还是把string信息分别储存在bundle里面传递

* 在设置收藏星号转换的时候，本来想用selector，但是没法设置来回切换，不过还是很使用的方法，可以处理简单地点击视觉转换，具体用法：http://blog.csdn.net/wenwen091100304/article/details/49667293

  * 语法：

    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <selector xmlns:android="http://schemas.android.com/apk/res/android" >
        <item
            android:color="hex_color"               //颜色值，#RGB,$ARGB,#RRGGBB,#AARRGGBB
            android:state_pressed=["true" | "false"]//是否触摸 
            android:state_focused=["true" | "false"]//是否获得焦点
            android:state_selected=["true" | "false"]//是否被状态
            android:state_checkable=["true" | "false"]//是否可选
            android:state_checked=["true" | "false"]//是否选中
            android:state_enabled=["true" | "false"]//是否可用
            android:state_window_focused=["true" | "false"] />//是否窗口聚焦
    </selector>
    ```

  * 示例：

    在/res/color/文件夹下新建test_color_selector.xml

    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <selector xmlns:android="http://schemas.android.com/apk/res/android">
        <item android:state_pressed="true"
              android:color="#ffff0000"/> <!-- pressed -->
        <item android:state_focused="true"
              android:color="#ff0000ff"/> <!-- focused -->
        <item android:color="#ff000000"/> <!-- default -->
    </selector>
    ```

  * 调用:

    ```xml
    <Button
            android:id="@+id/bt_about"
            style="@style/Button_style"
            android:textColor="@color/test_color_selector"
            android:text="@string/about" />
    ```

* 在设置了Dialog删除联系人后，一直报错

  > java.lang.IllegalStateException: You need to use a Theme.AppCompat theme (or descendant) with this activity. ![屏幕快照 2016-10-15 上午9.33.40](ScreenShoot/屏幕快照 2016-10-15 上午9.33.40.png)

本来以为是APPTheme的设置出了问题，因为换了一个Theme.AppCompat.Light.NoActionBar，后来才发现是传进去的context是静态的，而要用当前页面的context，所以把

```
Context context = getApplictionContext();
```

换成了

```
Context context = view.getContext();
```

再传递进去就好了

* 在实现联系人按钮的返回按钮回到主界面的时候，应该直接使用finish，而不是页面的跳转，不然要重新启动一次list。又重新载入，刚刚删除的就又出现了

* 得到当前view的方法

  ```java
  View rootView = LayoutInflater.from(context).inflate(R.layout.activity_info,null);
  ```