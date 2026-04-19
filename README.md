# Online-Application-Form
This is a simple and responsive Online Application Form developed using HTML, CSS. It allows users to enter their details and submit the form in an organized way.
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Online Job Application Form</title>
  <style>
    body {
      font-family: sans-serif;
      background-color: bisque;
      margin: 0;

    }
    h2 {
      background-color: white;
      text-align: center;
      padding: 10px;
    }
    td {
      padding: 7px;
    }
    input {
      height: 20px;
      border-radius: 10px;
      border: none;
    }
    input:focus {
      outline: none;
      border: 1px solid bisque;
    }
  textarea{
    border-radius: 10px;
  }
  .button {
    background-color: white;
    color:black;
    font-size: 18px;
    padding: 5px;
    border: none;
    margin: border 30px;
    font-size: medium;
  }
  .button:hover {
    cursor: pointer;
    box-shadow: 5px 5px 5px;
  }
  </style>
</head>
<body>
<h1 align="center">Online Job Application Form</h1>
<form>
  <div id="Personal Information">
  <h2>Personal Information</h2>
  <table width="100%">
    <tr>
      <td>First Name</td>
      <td><input type="text" size="25"></td>
      <td>Middle Name</td>
      <td><input type="text" size="25"></td>
      <td>Last Name</td>
      <td><input type="text" size="25"></td>
</tr>
<tr>
  <td>Mother's Name</td>
  <td><input type="text" size="25"></td>
  <td>Father's Name</td>
  <td><input type="text" size="25"></td>
</tr>
<tr>
  <td>Current Address</td>
  <td><textarea rows="5" cols="25"></textarea></td>
  <td>Permanent Address</td>
  <td><textarea rows="5" cols="25"></textarea></td>
</tr>
<tr>
  <td>Phone numbers</td>
  <td><input type="text" size="25"></td>
<td>Home Phone</td>
  <td><input type="text" size="25"></td>
</tr>
  <tr>
    <td>Date of Birth</td>
    <td><input type="date"></td>
  <td>Place of Birth</td>
  <td><input type="text" size="25"></td>
</tr>
  <tr>
    <td colspan="2">Select Gender</td>
   <td><input type="radio" name="gender" value="male">Male</td>
   <td><input type="radio" name="gender" value="female">Female</td>
 </tr>
<tr>
  <td>Highest Qualification</td>
<td><input type="text"size="25"></td>
<td>Year Of Passing</td>
  <td><input type="month"size="25"></td>
</tr>
  <tr>
    <td colspan="2">Languages Known</td>
  <td><input type="radio" name="Language"value="Telugu">Telugu</td>
  <td><input type="radio" name="Language"value="English">English</td>
  <td><input type="radio" name="Language"value="Hindi">Hindi</td>
</tr>
<tr>
  <td colspan="2">Select Your Hobbies</td>
  <td><input type="checkbox" name="Hobbie"value="Coding">Coding</td>
  <td><input type="checkbox" name="Hobbie"value="Workout">Workout</td>
  <td><input type="checkbox" name="Hobbie"value="Yoga">Yoga</td>
</tr>
<tr>
  <td>About Yourself</td>
<td><textarea rows ="5" cols="50"></textarea></td>
</tr>
<tr>
  <td>Nationality</td>
<td><select><option>Indian</option>
<option>American</option>
<option>Others</option></select></td>
</tr>
<tr>
  <td>AadharCard Number</td>
<td><input type="number" size="25"></td>
<td>PanCard Number</td>
<td><input type="number" size="25"></td>
</tr>
</table>
<div id="Eductional details">
  <h2>Educational details</h2>
  <table width="100%">
    <tr>
      <td>S.NO</td>
    <td>Qualification</td>
  <td>Institute/University</td>
<td>Year Of Passing</td>
<td>Marks(%)</td>
</tr>
<tr>
  <td>1</td>
<td><input type="text" size="25"></td>
<td><input type="text" size="25"></td>
<td><input type="month"></td>
<td><input type="number"min="0"max="100"></td>
</tr>
<tr>
  <td>2</td>
  <td><input type="text" size="25"></td>
  <td><input type="text" size="25"></td>
  <td><input type="month"></td>
  <td><input type="number"min="0"max="100"></td>
  </tr>
  <tr>
    <td>3</td>
    <td><input type="text" size="25"></td>
    <td><input type="text" size="25"></td>
    <td><input type="month"></td>
    <td><input type="number"min="0"max="100"></td>
    </tr>
  </table>
  <div id="Work Experience">
    <table width="100%">
    <h2>Work Experience 1</h2>
    <tr>
      <td>S.NO</td>
    <td>Company Address</td>
  <td>Work / Roles</td>
<td colspan="2">Duration (from-to)</td>
</tr>
<tr>
  <td>1</td>
<td><textarea rows="5"cols="30"></textarea></td>
<td><textarea rows="5"cols="30"></textarea></td>
<td><input type="month"></td>
<td><input type="month"></td>
</tr>
</table>
  </div>
  <div id="Work Experience">
    <table width="100%">
    <h2>Work Experience 2</h2>
    <tr>
      <td>S.NO</td>
    <td>Company Address</td>
  <td>Work / Roles</td>
<td colspan="2">Duration (from-to)</td>
</tr>
<tr>
  <td>1</td>
<td><textarea rows="5"cols="30"></textarea></td>
<td><textarea rows="5"cols="30"></textarea></td>
<td><input type="month"></td>
<td><input type="month"></td>
</table>
  </div>
  <div id="Work Experience">
    <table width="100%">
    <h2>Work Experience 3</h2>
    <tr>
      <td>S.NO</td>
    <td>Company Address</td>
  <td>Work / Roles</td>
<td colspan="2">Duration (from-to)</td>
</tr>
<tr>
  <td>1</td>
<td><textarea rows="5"cols="30"></textarea></td>
<td><textarea rows="5"cols="30"></textarea></td>
<td><input type="month"></td>
<td><input type="month"></td>
</tr>
</table>
  </div>
  <div id="Other DEtails">
    <table width="100%">
    <h2>Other Details</h2>
    <tr>
      <td>Job Type</td>
    <td><input type="radio"name="Job Type"value="Permanent">Permanent</td>
    <td><input type="radio"name="Job Type"value="Contract">Contract</td>
    <td><input type="radio"name="Job Type"value="Others">Others</td>
  </tr>
  <tr>
    <td>Date Of Joining</td>
  <td><input type="month"></td>
  <td>Time Of Joining</td>
  <td><input type="time"></td>
  </tr>
<tr>
  <td>Peffered Job Loction</td>
<td><input type="radio"name="JobLocation"value="Banglore">Banglore</td>
<td><input type="radio"name="JobLocation"value="Hyderabad">Hyderabad</td>
<td><input type="radio"name="JobLocation"value="Other">Other</td>
</tr>
<tr>
  <td>Willing To Relocate To Hyderabad?</td>
<td><input type="radio"name="relocation"value="Yes">Yes</td>
<td><input type="radio"name="relocation"value="No">No</td>
</tr>
<tr>
  <td><input type="checkbox"></td>
<td>This Is Inform That,All The Above Mentioned Information Is Correct As Per My Knowledge</td>
</tr>
<tr>
  <td></td>
  <td><input type="submit" value="submit"class="button"></td>
<td><input type="Reset"value="Reset"class="button" ></td>
<td></td>
</tr> 
</table>
</div>
</div>
</form>
</body>
</html>
