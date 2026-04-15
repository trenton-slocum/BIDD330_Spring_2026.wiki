**Introduction**\
	This document serves as a manual to describe how to perform multiple functions when creating a Power BI report and dashboard, such as using AI tools and connecting to a server to secure source data. 

**Server Connection**\
	Connection to a server to load a data source is significantly more efficient than connection to multiple csv files. When using csv files, it can be difficult to juggle multiple documents and connect separate tables. In addition, when/if the data changes, the csv files need to be processed again and reloaded into PowerBI completely. Connection to a server might be complicated at first, but after completing the initial connection, one does not need to connect again and can simply refer to the server for data updates or additions.\
	Connection is relatively simply. First, go to the home tab on Power BI and click the ‘SQL Server’ button. Enter the server’s name into the prompt box and click ok. It will then prompt to use the sign-in credentials. After all of this is completed, connection to the server is complete!

<img width="727" height="369" alt="image" src="https://github.com/user-attachments/assets/1564da35-dc91-4622-b47b-67fa61c77c27" />\
Figure 1: Enter the Server Name when prompted\
\
	Once connected to the server, it is possible to choose which databases and tables to load into your PowerBI model! Do not worry about the possibility of forgetting to load data, it is simple to return to this page and load additional tables at a later point in time. Once the appropriate tables are selected, click ‘Load’ and wait for them to import into the model.
<img width="853" height="679" alt="image" src="https://github.com/user-attachments/assets/f36c7eba-72ea-40c2-8b8d-b02005386a24" />\
Figure 2: Data Table loading menu\
	When this is complete, you have successfully connected to a server and imported data rather than using multiple csv files.\
\
**Power BI** - [Answer_HW1 - BIDD330_HW1_TrentonSlocum - Power BI](https://app.powerbi.com/groups/777f92d5-bef3-4145-92de-7ca2a66d192b/reports/9a309156-920c-46a2-b0e4-bdddab7a1e90/ReportSection?experience=power-bi)\
	The creation of this PowerBI report and dashboard mainly involved two steps: identifying and creating measures for reporting, then assigning each measure to the appropriate location on the dashboard to best show the related data/analytics.
<img width="975" height="557" alt="image" src="https://github.com/user-attachments/assets/c3274597-6bba-4096-bfc3-ad184bcd09d6" />\
Figure 3: Power BI report and dashboard\
\
	We covered importing the data from the server in the above section. The next step is to identify which measures need to be created then writing the necessary DAX code to accomplish this measure. An example is the “Fact Covid Total Row Count” measure from the donut chart above. This donut chart measures the number of total rows in the tables we are using. This specific measure shows the total row count in the FactCovid table. Completing this step involves navigating to the fact table, creating a new measure, writing the DAX code, and dragging the new measure onto the donut table.
<img width="975" height="329" alt="image" src="https://github.com/user-attachments/assets/e18aead0-9184-4875-9467-9fc9ad702c90" />\
Figure 4: Fact Covid Total Row Count location and DAX code\
\
	Follow the mentioned steps for the additional measures to complete the full dashboard.

**AI Tooling**\
	We use an AI tool to translate DAX code for each measure into familiar SQL code. This is a relatively simple step that requires knowledge of copy/paste and using the internet. The AI tool used in this instance is ChatGPT.
	The first step is to set up our ChatGPT environment with the prompt: “Convert this Power BI DAX code to SQL.” This will let Chat know what the task is and prepare it to make the conversion. 
<img width="975" height="243" alt="image" src="https://github.com/user-attachments/assets/17a08634-8f65-4934-bc2c-6bc4309243fa" />\
Figure 5: Preparing the ChatGPT environment\
\
	Now we can paste any and all DAX code into the prompt box and press enter. ChatGPT will intake the DAX code and output the converted SQL code.
<img width="976" height="577" alt="image" src="https://github.com/user-attachments/assets/4cf28b18-39ee-443b-be50-f81efb8b970c" />\
Figure 6: DAX code input and SQL code output\

**Conclusion**\
In summary, this manual outlined the key steps involved in building a Power BI report and dashboard, beginning with connecting to a SQL Server data source, then importing the necessary tables, creating DAX measures, and organizing those measures into effective visualizations. It also demonstrated how AI tooling such as ChatGPT can support the reporting process by translating DAX expressions into SQL, making the logic behind calculations easier to understand and communicate. Together, these steps show how Power BI, data modeling, and AI tools can be used to create a more efficient, flexible, and insightful analytics workflows.