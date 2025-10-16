<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <Button
        android:id="@+id/btnStartDate"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Select Start Date" />

    <TextView
        android:id="@+id/tvStartDate"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Start Date: " 
        android:paddingTop="8dp"/>

    <TextView
        android:id="@+id/tvEndDate"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="End Date: "
        android:paddingTop="8dp"/>

</LinearLayout>
Step 3: Activity Logic (Kotlin)
kotlin
Copy code
class DatePickerActivity : AppCompatActivity() {

    private lateinit var btnStartDate: Button
    private lateinit var tvStartDate: TextView
    private lateinit var tvEndDate: TextView

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_date_picker)

        btnStartDate = findViewById(R.id.btnStartDate)
        tvStartDate = findViewById(R.id.tvStartDate)
        tvEndDate = findViewById(R.id.tvEndDate)

        btnStartDate.setOnClickListener {
            showStartDatePicker()
        }
    }

    private fun showStartDatePicker() {
        val calendar = Calendar.getInstance()
        val year = calendar.get(Calendar.YEAR)
        val month = calendar.get(Calendar.MONTH)
        val day = calendar.get(Calendar.DAY_OF_MONTH)

        val datePicker = DatePickerDialog(this, { _, selYear, selMonth, selDay ->
            val startDate = Calendar.getInstance()
            startDate.set(selYear, selMonth, selDay)

            // Display Start Date
            val sdf = SimpleDateFormat("dd/MM/yyyy", Locale.getDefault())
            tvStartDate.text = "Start Date: ${sdf.format(startDate.time)}"

            // Calculate End Date = 29 days ago
            val endDate = startDate.clone() as Calendar
            endDate.add(Calendar.DAY_OF_MONTH, -29)
            tvEndDate.text = "End Date: ${sdf.format(endDate.time)}"

        }, year, month, day)

        datePicker.show()
    }
}