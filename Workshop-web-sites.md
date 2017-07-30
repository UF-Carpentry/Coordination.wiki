The default SwC and DC workshop web site templates have no context for the UF community. Below are some edits to add more information to them so people who visit the page can understand what this is, why it's being done, and who it doing it without needing to be explained separately. The makes the text on the page a whole advertisement that can be copy and pasted into emails or other directed announcements directly.

UFII Lat Lon: 29.648248,-82.344031  
Marson Lat Lon: 29.648152,-82.344105  
Reitz Union Lat Lon: 29.646455,-82.347572  

## Suggested edits

### To index.html

Add a Registration section above the `<h2 id="general">General Information</h2>`. Example:

    <h2>Registration</h2>
    
    <p>
      Space is limited to 24 participants for this workshop
      and registration is required. A fee of $46.00 will 
      be charged and lunch will be provided both days. 
      Please register in UF's conference system here:
    </p>
    
    <p><strong>
      We expect to open registration for this workshop on Wednesday, 8/2/2017.
      <!-- <a href="">Register Now</a> -->
      <!-- Registration is now full -->
    </strong></p>

### Add paragraph to top of `/_includes/<workshop type>/intro.html`:



### Replace `/_includes/<workshop type>/who.html` with:

    <p id="who">
      <strong>Who:</strong>
      The course is open to all members of the UF community: students, staff, and faculty.
      <strong>
        You don't need to have any previous knowledge of the tools
        that will be presented at the workshop.
      </strong>
    </p>