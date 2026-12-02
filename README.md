## EX:NO:05:Develop a program to create a simple calculator using android studio.
## Aim:
To create and design an android application for a simple calculator using android studio.
## EQUIPMENTS REQUIRED:
Android Studio(Latest Version)
## ALGORITHM:
Step 1: Open Android Stdio and then click on File -> New -> New project.

Step 2: Then type the Application name as smsintent and click Next.

Step 3: Then select the Minimum SDK as shown below and click Next.

Step 4: Then select the Empty Activity and click Next. Finally click Finish.

Step 5: Design layout in activity_main.xml.

Step 6:Display details give in MainActivity file.

Step 7: Save and run the application.
## PROGRAM:
Program to create and design an android application simple calculator using Intent.
### Developed by: LINGESH D
### Registeration Number :212225230151

## AndroidMainfest.xml
```
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <application
        android:allowBackup="true"
        android:dataExtractionRules="@xml/data_extraction_rules"
        android:fullBackupContent="@xml/backup_rules"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.Calculator">
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:windowSoftInputMode="adjustResize">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

</manifest>
```
## MainActivity.java
```
package com.example.calculator;

import android.os.Bundle;
import android.widget.TextView;

import androidx.activity.EdgeToEdge;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.graphics.Insets;
import androidx.core.view.ViewCompat;
import androidx.core.view.WindowInsetsCompat;

import com.google.android.material.button.MaterialButton;

import java.util.ArrayList;

public class MainActivity extends AppCompatActivity {

    private TextView tvFormula, tvDisplay;
    private StringBuilder currentInput = new StringBuilder();
    private Double operand1 = null;
    private String operator = null;
    private boolean isNewOp = true;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        EdgeToEdge.enable(this);
        setContentView(R.layout.activity_main);

        ViewCompat.setOnApplyWindowInsetsListener(findViewById(R.id.main), (v, insets) -> {
            Insets systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars());
            v.setPadding(systemBars.left, systemBars.top, systemBars.right, systemBars.bottom);
            return insets;
        });

        tvFormula = findViewById(R.id.tvFormula);
        tvDisplay = findViewById(R.id.tvDisplay);

        setupButtons();
    }

    private void setupButtons() {
        int[] numberIds = {
            R.id.btn0, R.id.btn1, R.id.btn2, R.id.btn3, R.id.btn4,
            R.id.btn5, R.id.btn6, R.id.btn7, R.id.btn8, R.id.btn9
        };

        for (int id : numberIds) {
            findViewById(id).setOnClickListener(v -> appendNumber(((MaterialButton) v).getText().toString()));
        }

        findViewById(R.id.btnDot).setOnClickListener(v -> appendDot());
        findViewById(R.id.btnClear).setOnClickListener(v -> clear());

        findViewById(R.id.btnAdd).setOnClickListener(v -> setOperator("+"));
        findViewById(R.id.btnSub).setOnClickListener(v -> setOperator("-"));
        findViewById(R.id.btnMul).setOnClickListener(v -> setOperator("×"));
        findViewById(R.id.btnDiv).setOnClickListener(v -> setOperator("÷"));

        findViewById(R.id.btnEquals).setOnClickListener(v -> calculate());
    }

    private void appendNumber(String number) {
        if (isNewOp) {
            currentInput.setLength(0);
            isNewOp = false;
        }
        currentInput.append(number);
        updateDisplay();
    }

    private void appendDot() {
        if (isNewOp) {
            currentInput.setLength(0);
            currentInput.append("0");
            isNewOp = false;
        }
        if (currentInput.indexOf(".") == -1) {
            if (currentInput.length() == 0) currentInput.append("0");
            currentInput.append(".");
        }
        updateDisplay();
    }

    private void setOperator(String op) {
        if (currentInput.length() > 0) {
            if (operand1 != null && operator != null && !isNewOp) {
                calculate();
            }
            operand1 = Double.parseDouble(currentInput.toString());
            operator = op;
            isNewOp = true;
            tvFormula.setText(operand1 + " " + operator);
        }
    }

    private void calculate() {
        if (operand1 != null && operator != null && currentInput.length() > 0) {
            double operand2 = Double.parseDouble(currentInput.toString());
            double result = 0;

            switch (operator) {
                case "+": result = operand1 + operand2; break;
                case "-": result = operand1 - operand2; break;
                case "×": result = operand1 * operand2; break;
                case "÷":
                    if (operand2 != 0) {
                        result = operand1 / operand2;
                    } else {
                        tvDisplay.setText("Error");
                        clearState();
                        return;
                    }
                    break;
            }

            tvFormula.setText(operand1 + " " + operator + " " + operand2 + " =");
            currentInput.setLength(0);
            if (result == (long) result) {
                currentInput.append((long) result);
            } else {
                currentInput.append(result);
            }
            updateDisplay();
            operand1 = null;
            operator = null;
            isNewOp = true;
        }
    }

    private void clear() {
        clearState();
        tvFormula.setText("");
        tvDisplay.setText("0");
    }

    private void clearState() {
        currentInput.setLength(0);
        operand1 = null;
        operator = null;
        isNewOp = true;
    }

    private void updateDisplay() {
        if (currentInput.length() == 0) {
            tvDisplay.setText("0");
        } else {
            tvDisplay.setText(currentInput.toString());
        }
    }
}
```
### output

<img width="1920" height="1080" alt="Screenshot (159)" src="https://github.com/user-attachments/assets/0a359462-4d76-4258-9f86-b7d8451c88f4" />

## RESULT
Thus a Simple Android Application create a simple calculator using Android Studio is developed and executed successfully.
