# DAY 2 SUMMARY

***
1. Yesterday's Wiki check Quiz (ALL CORRECT)

2. John Hopkins [Data](https://github.com/CSSEGISandData/COVID-19/tree/master/archived_data/archived_daily_case_updates) 

### 3. What is CSV? _(Comma separated Values)_
* The first part is to make a try out testing csv code by using John Hopkins 16th June Letter "Q"'s countries. Go to [COVID-19](https://github.com/CSSEGISandData/COVID-19/blob/master/csse_covid_19_data/csse_covid_19_daily_reports/06-16-2020.csv)than click the raw button to copy the things that I want to IDLE and put the file end with csv. 

    `fileobj = open("06-16-2020.csv","r")'     

_#r,w or a are the options_ ('r' stands for reading, 'w' stands for writing, 'a' stands for append)`

    `datalist = fileobj.readlines()`

    `fileobj.close()`

    `#print (datalist)`

 
* Second part is to use all the data of John Hopkins 16th June and correct two countries commas **(South Korea & Bonaire)**

     `conflist = [ ]`

     `for country in datalist:`

     `#print (country)`

     `templist = country.split(",")`

     `pname = templist[2]`

     `cname = templist[3]`

     `lat = templist[5]`

     `lon = templist[6]`

     `conf = int(templist[7])`

     `#print(pname + cname + lat + lon + conf)`

This code on the top is to set a **for** loop for all the countries datalist. So first we set a templist to split all the countries, pname, cname, latitude, longitude & conf. The numbers at the back of the templist is for the columns. For conf we need to use integer to int the templist. This code is like putting garbage into different trashcans. 

`conflist.sort(key=lambda s: s['conf'],reverse=True)`

This code is to put the highest number of country effect by coronavirus on the top of the list, mainly is to rearrange the data. As I have said on the top, is like putting the largest number of garbage trashcans in the front to know which one is going to clean it up first. 



`fileout.close()`

This code is very important. Do not forget to close the fileout, it will have lots of memories stored inside it. 



### 4. What is **JSON**? _(Javascript Object Notation--most common data format on web)_
* The test out one look like this:

  ``` data = [{'conf': 54146, 'lon': '-73.5491', 'cname': 'Canada', 'lat': '52.9399', 'pname': 'Quebec'}, {'conf': 2562, 'lon': '-88.4791', 'cname': 'Mexico', 'lat': '19.1817', 'pname': 'Quintana Roo'}, {'conf': 1533, 'lon': '-100.3899', 'cname': 'Mexico', 'lat': '20.5888', 'pname': 'Queretaro'}, {'conf': 1066, 'lon': '153.0251', 'cname': 'Australia', 'lat': '-27.4698', 'pname': 'Queensland'}, {'conf': 128, 'lon': '-75.6674', 'cname': 'Colombia', 'lat': '4.461', 'pname': 'Quindio'}, {'conf': 18, 'lon': '95.9956', 'cname': 'China', 'lat': '35.7452', 'pname': 'Qinghai'}] ```



---------------------------------------------------------NEXT------------------------------------------------------------------------

`delfirst = fileobj.readline ()`

This code on the top is very important, this helps you to work transfer csv to json for the 16th June data (the first line is a random code that doesn't work if you doesn't have this line). 


* This is the final of what it's look like for json:
![Final Json](pic06.png)


