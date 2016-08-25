Note: there are 2 examples here, scroll down for the second one

### Syntax (surveydata)

	COPY surveydata("Age", "AttendedBootcamp", "BootcampFinish", "BootcampFullJobAfter", "BootcampLoanYesNo", "BootcampMonthsAgo", "BootcampName", "BootcampPostSalary", "BootcampRecommend", "ChildrenNumber", "CityPopulation", "CodeEventBootcamp", "CodeEventCoffee", "CodeEventConferences", "CodeEventDjangoGirls", "CodeEventGameJam", "CodeEventGirlDev", "CodeEventHackathons", "CodeEventMeetup", "CodeEventNodeSchool", "CodeEventNone", "CodeEventOther", "CodeEventRailsBridge", "CodeEventRailsGirls", "CodeEventStartUpWknd", "CodeEventWomenCode", "CodeEventWorkshop", "CommuteTime", "CountryCitizen", "CountryLive", "EmploymentField", "EmploymentFieldOther", "EmploymentStatus", "EmploymentStatusOther", "ExpectedEarning", "FinanciallySupporting", "Gender", "HasChildren", "HasDebt", "HasFinancialDependents", "HasHighSpdInternet", "HasHomeMortgage", "HasServedInMilitary", "HasStudentDebt", "HomeMortgageOwe", "HoursLearning", "IDx", "IDy", "Income", "IsEthnicMinority", "IsReceiveDiabilitiesBenefits", "IsSoftwareDev", "IsUnderEmployed", "JobApplyWhen", "JobPref", "JobRelocateYesNo", "JobRoleInterest", "JobRoleInterestOther", "JobWherePref", "LanguageAtHome", "MaritalStatus", "MoneyForLearning", "MonthsProgramming", "NetworkID", "Part1EndTime", "Part1StartTime", "Part2EndTime", "Part2StartTime", "PodcastChangeLog", "PodcastCodeNewbie", "PodcastCodingBlocks", "PodcastDeveloperTea", "PodcastDotNetRocks", "PodcastHanselminutes", "PodcastJSJabber", "PodcastJsAir", "PodcastNone", "PodcastOther", "PodcastProgrammingThrowDown", "PodcastRubyRogues", "PodcastSEDaily", "PodcastShopTalk", "PodcastTalkPython", "PodcastWebAhead", "ResourceBlogs", "ResourceBooks", "ResourceCodeWars", "ResourceCodecademy", "ResourceCoursera", "ResourceDevTips", "ResourceEdX", "ResourceEggHead", "ResourceFCC", "ResourceGoogle", "ResourceHackerRank", "ResourceKhanAcademy", "ResourceLynda", "ResourceMDN", "ResourceOdinProj", "ResourceOther", "ResourcePluralSight", "ResourceReddit", "ResourceSkillCrush", "ResourceSoloLearn", "ResourceStackOverflow", "ResourceTreehouse", "ResourceUdacity", "ResourceUdemy", "ResourceW3Schools", "ResourceYouTube", "SchoolDegree", "SchoolMajor", "StudentDebtOwe") FROM '[filepath]/filename.csv' DELIMITER ',' CSV;

### Sample data

28,0,,,,,,,,,"between 100,000 and 1 million",,,,,,,,,,,,,,,,,35,"United States of America","United States of America","office and administrative support",,"Employed for wages",,,0,"male",0,1,1,1,0,0,1,,30,"cef35615d61b202f1dc794ef2746df14","48fd66e15301df9727e13e6e80aef941",32000,0,0,0,1,,"freelance",,,,,"English","married or domestic partnership",0,1,"2c6f0af42c","2016-03-29 21:24:53","2016-03-29 21:23:13","2016-03-29 21:27:25","2016-03-29 21:24:57",,,,,,,,,1,,,,,,,,,,,,1,,,,1,,,,,,,,,,,,,,,,,,"some college credit, no degree",,20000

22,0,,,,,,,,,"between 100,000 and 1 million",,,,,,,,,,,,,,,,,90,"United States of America","United States of America","food and beverage",,"Employed for wages",,50000,,"male",,0,0,1,,0,,,30,"323e5a113644d18185c743c241407754","a8cd67193184084b1e32b362225bf280",15000,0,0,0,1,"Within the next 6 months","work for a startup",1,"Front-End Web Developer",,"in an office with other developers","English",,20,"2","d048ac774d","2016-03-29 21:27:09","2016-03-29 21:24:59","2016-03-29 21:29:10","2016-03-29 21:27:14",,,,,,,,,,"Front-end happy hour",,,,,,,,,,,1,,,,1,,,,,,,,,,,,,,,1,,,"some college credit, no degree",,


***


### Syntax (surveymetadata)
	COPY surveymetadata("fieldName", "fieldLabel", "numOfResponses", "responsePercent", "fieldGrouping") FROM '/Users/Shared/surveymetadata.csv' DELIMITER ',' CSV;

### Sample data

"Age","Age",13613,87.15,

"AttendedBootcamp","Attended Bootcamp",15380,98.46,

"BootcampFinish","Finished Bootcamp",933,5.97,

"BootcampFullJobAfter","Post-Bootcamp Fulltime Job",635,4.07,

"BootcampLoanYesNo","Bootcamp Loan",934,5.98,

### Syntax (projections)

`COPY projections("stfips", "areaname", "occupationcode", "occupationname", "baseyear", "base", "projyear", "proj", "change", "percentchange", "avgannualopenings") FROM '[filepath]/ShortTermExport.csv' DELIMITER ',' CSV HEADER;`

### Sample data

STFIPS,AreaName,OccupationCode,OccupationName,BaseYear,Base,ProjYear,Proj,Change,PercentChange,AvgAnnualOpenings

1,Alabama,15-1132,"Software Developers, Applications",2015,3910,2017,4150,240,6.1,170

2,Alaska,15-1132,"Software Developers, Applications",2015,200,2017,200,0,-1.0,0

4,Arizona,15-1132,"Software Developers, Applications",2015,13910,2017,14720,810,5.8,580