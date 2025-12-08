Let's assume we have already written an extensive novel manuscript with LibreOffice *Writer* and now want to continue with *novelibre*.

1. The source document is not initially formatted systematically. In the example, I have used a mixture of different fonts and paragraph formatting to demonstrate this. 
   - It is essential that the ODT document has the name of the *novelibre* novel project.
   - In addition, as we will see later, I have placed it in a folder reserved for the novel project. 
   - The paragraph style **Heading 2** must be applied to all chapter headings, but not to the title at the top.
   - On the right, in the formatting bar, I restrict the view to the *"Applied Styles"* to see which paragraph styles are used in the document. 

   ![LibreOffice screenshot](images/wip01.png)

---

2. In order for *novelibre* to recognize the ODT document as a work in progress (and not confuse it with an outline), we must now ensure that the paragraph style **Heading 3** does not appear. However, in the style bar we see *Heading 3*. We need to replace this style with another one, regardless of where it appears. 


   ![LibreOffice screenshot](images/wip02.png)
---

3. Now let's identify the sections in order to insert section dividers. 

   ![LibreOffice screenshot](images/wip03.png)

   Basically, you can insert a blank line and enter `* * *` with no special formatting. Just be sure to have spaces between the asterisks. 

   ![LibreOffice screenshot](images/wip04.png)

   If you have the [novelibre-tools](https://github.com/peter88213/novelibre-tools/) extension installed, you can instead use the command **Insert > Section Divider**. On the English user interface, the keyboard shortcut is `Alt`-`I`-`E`. 

   ![LibreOffice screenshot](images/wip05.png)

---

4. If you want typographic quotation marks, apostrophes, dashes, and ellipses, but have not considered them when entering text, you can now convert them using the [curly](https://peter88213.github.io/curly/) extension in your language. 

   ![LibreOffice screenshot](images/wip07.png)

---

5. That should complete the preparations. Now let's open *novelibre* and select **File > New > Create from ODT...**

   ![LibreOffice screenshot](images/wip08.png)

   A file select dialog should open. Navigate to the working directory and open the work-in-progress ODT file.
   The *.novx* project will be created in the working directory. For a better overview, we have created a separate file folder for this, as mentioned above. 

   ![LibreOffice screenshot](images/wip09.png)

   In this example, we did everything right, so we now see a green status bar with the file path of our new novelibre project.

   ![novelibre screenshot](images/wip10.png)

---

6. Now we fill out the index card in the book properties, set up automatic chapter numbering, and check **Log writing progress** so that we can see the editing history later using the [nv_progress](https://github.com/peter88213/nv_progress/) plugin. 

   ![novelibre screenshot](images/wip11.png)

---

7. In our example, we have the first chapter as a prologue, which should not be numbered. Therefore, we now select this chapter and check the box **Do not auto-number this chapter**. We also take this opportunity to enter a synopsis in the index card. 

   ![novelibre screenshot](images/wip12.png)

---

8. As we can see, the imported sections have auto-generated section titles.
   We change them in the section properties. 

   ![novelibre screenshot](images/wip15.png)

---

9. That's it! Now save it...

   ![novelibre screenshot](images/wip13.png)

   ... and let's take a look at the manuscript we'll be working on from now on. 

   ![novelibre screenshot](images/wip14.png)

   Here it is. Note the invisible section headings, which you can use to navigate directly to the sections via the Navigator.  

   ![LibreOffice screenshot](images/wip16.png)

---

10. You can now delete the source document, as it will be overwritten by the final manuscript document as soon as you export it. 
   So if you want to keep your source document, it is better to move it elsewhere, into a subfolder or to a zip archive. 
