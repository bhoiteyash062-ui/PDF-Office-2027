package com.yb.pdfoffice

import android.os.Bundle
import android.graphics.pdf.PdfDocument
import android.graphics.Paint
import android.graphics.Typeface
import android.widget.*
import androidx.activity.ComponentActivity
import java.io.File
import java.io.FileOutputStream

class MainActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        val layout = LinearLayout(this)
        layout.orientation = LinearLayout.VERTICAL
        layout.setPadding(25, 40, 25, 25)

        layout.setBackgroundColor(0xFFF2F5FA.toInt())

        val title = TextView(this)
        title.text = "PDF OFFICE 2027"
        title.textSize = 30f
        title.setTypeface(null, Typeface.BOLD)
        layout.addView(title)

        val subtitle = TextView(this)
        subtitle.text = "All in One PDF Maker"
        subtitle.textSize = 18f
        layout.addView(subtitle)

        val buttons = listOf(
            "Create PDF",
            "Image to PDF",
            "PDF Viewer",
            "PDF Merge",
            "PDF Share",
            "Excel to PDF",
            "Word to PDF"
        )

        for (name in buttons) {
            val button = Button(this)
            button.text = name
            layout.addView(button)

            button.setOnClickListener {
                if (name == "Create PDF") {
                    createPDF()
                } else {
                    Toast.makeText(
                        this,
                        "$name - Coming Soon",
                        Toast.LENGTH_SHORT
                    ).show()
                }
            }
        }

        setContentView(layout)
    }

    private fun createPDF() {
        try {
            val pdf = PdfDocument()

            val pageInfo = PdfDocument.PageInfo.Builder(
                595, 842, 1
            ).create()

            val page = pdf.startPage(pageInfo)

            val paint = Paint()
            paint.textSize = 28f
            paint.typeface = Typeface.DEFAULT_BOLD

            page.canvas.drawText(
                "PDF OFFICE 2027",
                50f, 100f, paint
            )

            paint.textSize = 18f

            page.canvas.drawText(
                "Created Successfully!",
                50f, 160f, paint
            )

            pdf.finishPage(page)

            val file = File(
                getExternalFilesDir(null),
                "PDF_Office_2027.pdf"
            )

            pdf.writeTo(FileOutputStream(file))
            pdf.close()

            Toast.makeText(
                this,
                "PDF Created Successfully!",
                Toast.LENGTH_LONG
            ).show()

        } catch (e: Exception) {
            Toast.makeText(
                this,
                "Error: ${e.message}",
                Toast.LENGTH_LONG
            ).show()
        }
    }
}
