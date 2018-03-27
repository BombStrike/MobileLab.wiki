Welcome to the MobileLab wiki!

(LAB1.1)
메인XML에 대한 소스코드)
< ?xml version="2.0" encoding="utf-8"?>
< LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/activity_main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    >

    <Button
        android:text="Change Image"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:id="@+id/button"/>

    <FrameLayout
        android:layout_width="match_parent"
        android:layout_height="400dp"
        android:orientation="horizontal">


        <ImageView
            android:id="@+id/imageView1"
            android:layout_width="365dp"
            android:layout_height="375dp"
            app:srcCompat="@drawable/androidblue" />

        <ImageView
            android:layout_width="385dp"
            android:layout_height="400dp"
            app:srcCompat="@drawable/androidred"
            android:id="@+id/imageView2"/>

    </FrameLayout>



</LinearLayout>


자바 MainActivity 클래스 소스코드 작성)
package com.example.gojunho.changeimageapplication;

import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.ImageView;

public class MainActivity extends AppCompatActivity { // "Main activity" class refers to "AppCompatActivity" class

    int imageIndex = 0;
    ImageView imageview1 = null, imageview2 = null; // initialize instance imageview1, imageview2

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState); //start
        setContentView(R.layout.activity_main); // set view of contents of "activity_main"

        Button button = (Button)findViewById(R.id.button); // new object "button" and find by id.

        imageview1 = (ImageView)findViewById(R.id.imageView1);
        imageview2 = (ImageView)findViewById(R.id.imageView2);

        imageview1.setImageResource(R.drawable.androidblue);
        imageview2.setImageResource(R.drawable.androidred);

        imageview1.setVisibility(View.VISIBLE);
        imageview2.setVisibility(View.INVISIBLE);


        button.setOnClickListener(new View.OnClickListener(){

            @Override
            public void onClick(View view) {
                imageIndex = 1 - imageIndex;

                if ( imageIndex == 0 ){  //show "blue android"
                    imageview1.setVisibility(View.VISIBLE);
                    imageview2.setVisibility(View.INVISIBLE);
                }

                else{ //show "red android"
                    imageview1.setVisibility(View.INVISIBLE);
                    imageview2.setVisibility(View.VISIBLE);
                }

            }
        });
    }
}


(LAB1.2)
메인XML에 대한 소스코드)

< ?xml version="2.0" encoding="utf-8"?>
< LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/activity_main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    >

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Name"/>

    <EditText
        android:text="type your name "
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:id="@+id/editname"/>


    <TableLayout
        android:layout_height="wrap_content"
        android:layout_width="wrap_content"
        >

        <TableRow>
        <TextView
            android:text="CLEAR"
            android:background="#FF33B5E5"
            android:padding="6dp"
            android:id="@+id/clearbutton"/>
            <TextView
                android:text="PRINT"
                android:background="#BB55D8A4"
                android:padding="6dp"
                android:gravity="right"
                android:id="@+id/printbutton"/>
        </TableRow>

    </TableLayout>

    <RelativeLayout
        android:layout_alignParentTop="@+id/printedresult"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        ></RelativeLayout>


</LinearLayout>


**자바 MainActivity 클래스 소스코드 작성)**
package com.example.gojunho.edittextprintapplication;

import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;

public class MainActivity extends AppCompatActivity {
    public EditText edit_name;

    public Button btn_print; // Button type instance "btn_print"
    public Button btn_clear; // Button type instance "btn_clear"
    public TextView view_print; // TextView type instance "view_print"


    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main); // start viewing for "activity_main" XML

        init();
    }

    public void init(){ // function to initialize

    }

    public void clearClicked(View v){
        edit_name.setText("");

    }

    public void printClicked(View v){
        String text="";


    }
}
