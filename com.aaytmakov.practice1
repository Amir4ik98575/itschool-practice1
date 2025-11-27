package com.aaytmakov.practice1;

import androidx.annotation.NonNull;
import androidx.appcompat.app.AppCompatActivity;

import android.os.Bundle;
import android.view.View;
import android.widget.ArrayAdapter;
import android.widget.Button;
import android.widget.ListView;
import android.widget.TextView;

import java.text.SimpleDateFormat;
import java.util.ArrayList;
import java.util.Date;
import java.util.Locale;

public class MainActivity extends AppCompatActivity {

    private TextView tvCounter;
    private Button btnIncrease;
    private Button btnDecrease;
    private Button btnReset;
    private ListView lvHistory;

    private int counterValue = 0;
    private ArrayList<String> historyOperations;
    private ArrayAdapter<String> historyAdapter;

    private static final String COUNTER_VALUE_KEY = "counter_value";
    private static final String HISTORY_KEY = "history_operations";

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        tvCounter = findViewById(R.id.tvCounter);
        btnIncrease = findViewById(R.id.btnIncrease);
        btnDecrease = findViewById(R.id.btnDecrease);
        btnReset = findViewById(R.id.btnReset);
        lvHistory = findViewById(R.id.lvHistory);

        historyOperations = new ArrayList<>();
        historyAdapter = new ArrayAdapter<>(this, android.R.layout.simple_list_item_1, historyOperations);
        lvHistory.setAdapter(historyAdapter);

        if (savedInstanceState != null) {
            counterValue = savedInstanceState.getInt(COUNTER_VALUE_KEY, 0);
            historyOperations = savedInstanceState.getStringArrayList(HISTORY_KEY);
            if (historyOperations == null) {
                historyOperations = new ArrayList<>();
            }
            historyAdapter = new ArrayAdapter<>(this, android.R.layout.simple_list_item_1, historyOperations);
            lvHistory.setAdapter(historyAdapter);
        }

        updateCounterDisplay();

        btnIncrease.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                int oldValue = counterValue;
                counterValue++;
                updateCounterDisplay();
                addHistoryOperation("Увеличено", oldValue, counterValue);
            }
        });

        btnDecrease.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                int oldValue = counterValue;
                counterValue--;
                updateCounterDisplay();
                addHistoryOperation("Уменьшено", oldValue, counterValue);
            }
        });

        btnReset.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                int oldValue = counterValue;
                counterValue = 0;
                updateCounterDisplay();
                addHistoryOperation("Сброшено", oldValue, counterValue);
            }
        });
    }

    private void updateCounterDisplay() {
        tvCounter.setText(String.valueOf(counterValue));
    }

    private void addHistoryOperation(String action, int oldValue, int newValue) {
        SimpleDateFormat sdf = new SimpleDateFormat("HH:mm:ss", Locale.getDefault());
        String currentTime = sdf.format(new Date());

        String operation = currentTime + " - " + action + " с " + oldValue + " до " + newValue;
        historyOperations.add(0, operation);

        historyAdapter.notifyDataSetChanged();
    }

    @Override
    protected void onSaveInstanceState(@NonNull Bundle outState) {
        super.onSaveInstanceState(outState);
        outState.putInt(COUNTER_VALUE_KEY, counterValue);
        outState.putStringArrayList(HISTORY_KEY, historyOperations);
    }
}
