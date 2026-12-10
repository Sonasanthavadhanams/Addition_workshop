# Addition_workshop

Aim
To develop an Android application using Android Studio that accepts two numbers from the user, calculates their sum, and displays the result in a text box.

Algorithm
Start the application.


Create two EditText fields to get input from the user.


Create an ADD button and a result text box.


Read the two numbers entered by the user.


Convert the input values into numeric data types.


Add the two numbers.


Display the summation value in the result text box.


Stop the application.


PROGRAM


MainActivity.java
```
package com.example.additionapplication;

import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    EditText num1, num2, result;
    Button btnAdd;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        num1 = findViewById(R.id.num1);
        num2 = findViewById(R.id.num2);
        result = findViewById(R.id.result);
        btnAdd = findViewById(R.id.btnAdd);

        btnAdd.setOnClickListener(v -> {
            String s1 = num1.getText().toString();
            String s2 = num2.getText().toString();

            if (s1.isEmpty() || s2.isEmpty()) {
                Toast.makeText(this,
                        "Enter both numbers",
                        Toast.LENGTH_SHORT).show();
            } else {
                double a = Double.parseDouble(s1);
                double b = Double.parseDouble(s2);

                double sum = a + b;

                result.setText(String.valueOf(sum));
            }
        });
    }
}
```


activity_main.xml
```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="25dp"
    android:gravity="center">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Addition of Two Numbers"
        android:textSize="24sp"
        android:textStyle="bold"
        android:layout_marginBottom="30dp"/>

    <EditText
        android:id="@+id/num1"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter first number"
        android:inputType="numberDecimal|numberSigned"/>

    <EditText
        android:id="@+id/num2"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Enter second number"
        android:inputType="numberDecimal|numberSigned"/>

    <Button
        android:id="@+id/btnAdd"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="ADD"/>

    <EditText
        android:id="@+id/result"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Sum"
        android:focusable="false"
        android:clickable="false"/>

</LinearLayout>
```
OUTPUT


<img width="1267" height="718" alt="image" src="https://github.com/user-attachments/assets/a20a67e2-0729-4f3d-b164-f5b852aa8f75" />



<img width="1227" height="723" alt="image" src="https://github.com/user-attachments/assets/825daf00-4fd0-4c80-ab4a-2a22b93683fe" />


Result
Thus, the Android application for adding two numbers was successfully developed and executed using Android Studio. The sum of the two input numbers is displayed in the result text box.
