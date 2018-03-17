#### 1.xml布局中添加
```xml
        <com.d.lib.common.view.RowLayout
            android:id="@+id/rl_form"
            android:layout_width="match_parent"
            android:layout_height="@dimen/lib_pub_dimen_item_height"
            app:lib_pub_rl_icon="@drawable/icon"
            app:lib_pub_rl_gotoVisibility="visible"
            app:lib_pub_rl_text="content"
            app:lib_pub_rl_toggleVisibility="gone" />
```

#### 2.获取引用
```java
    @Bind(R.id.rl_form)
    TitleLayout rlForm;
```

#### 3.设置文本内容(app:lib_pub_rl_text)
```java
    rlForm.setText("content");
```

#### 4.设置红点文本内容(custom)
```java
    rlForm.setNumber("9", View.VISIBLE)
```

#### 5.toggle按钮(app:lib_pub_rl_toggleVisibility)
```java
    1).setOpen() ------设置开闭
    2).isOpen() ------开闭状态
    3).setOnToggleListener() ------监听toggle开闭状态
```
