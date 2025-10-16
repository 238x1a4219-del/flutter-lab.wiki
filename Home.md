<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="16dp">

    <!-- Image for result -->
    <ImageView
        android:id="@+id/resultImage"
        android:layout_width="200dp"
        android:layout_height="200dp"
        android:contentDescription="Result Image"
        android:src="@drawable/q08_2"  <!-- Default image -->
        android:layout_marginBottom="24dp"/>

    <!-- Text for result message -->
    <TextView
        android:id="@+id/resultText"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Your Result"
        android:textSize="22sp"
        android:textStyle="bold"
        android:gravity="center"/>

</LinearLayout>
Step 2: Activity Logic (Kotlin/Java)
Here’s an example in Kotlin:

kotlin
Copy code
class ResultActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_result)

        val trueAnswers = 6
        val wrongAnswers = 0
        val totalQuestions = 6

        val resultImage: ImageView = findViewById(R.id.resultImage)
        val resultText: TextView = findViewById(R.id.resultText)

        // Logic to show result
        val scorePercent = (trueAnswers.toDouble() / totalQuestions) * 100

        when {
            scorePercent == 100.0 -> {
                resultImage.setImageResource(R.drawable.q08_2) // Full score image
                resultText.text = "Excellent! You answered all questions correctly."
            }
            scorePercent >= 50 -> {
                resultImage.setImageResource(R.drawable.partial_score) // Some correct answers
                resultText.text = "Good! You answered $trueAnswers out of $totalQuestions correctly."
            }
            else -> {
                resultImage.setImageResource(R.drawable.try_again) // Low score image
                resultText.text = "You answered $trueAnswers out of $totalQuestions correctly. Try Again!"
            }
        }
    }
}
