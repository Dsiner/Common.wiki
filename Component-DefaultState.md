#### 1.xml布局中添加
```xml
    <com.d.lib.common.view.DSLayout
        android:id="@+id/dsl_ds"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />
```

#### 2.获取引用
```java
    @Bind(R.id.dsl_ds)
    DSLayout dslDs;
```

#### 3.设置默认态
```java
    dslDs.setState(DSLayout.STATE_LOADING);
    ------DSLayout.GONE：隐藏默认态
        ------DSLayout.STATE_LOADING：正在加载...
                ------DSLayout.STATE_EMPTY：暂无数据
                        ------DSLayout.STATE_NET_ERROR：网络错误
```

#### 4.更改默认内容（可选）
```java
    dslDs.setState(DSLayout.STATE_NET_ERROR)
        .icon(R.drawable.lib_pub_ic_network_err)
        .desc("暂无网络")
        .button("点击重试",View.VISIBLE);
```

#### 5.矫正垂直比例（可选，默认垂直居中）
    lib_pub_dsl_adjustHeightT  |  顶部矫正高度
    lib_pub_dsl_adjustHeightB  |  底部矫正高度

#### 6.替换默认布局样式（可选）
    1).拷贝 R.layout.lib_pub_layout_ds 为 R.layout.lib_pub_layout_dsl_style_1，
    2).仅允许更改属性（大小、相对位置、色值、背景等），禁止更改id、布局结构
    3).app:lib_pub_dsl_layout="@layout/lib_pub_layout_dsl_style_1"
