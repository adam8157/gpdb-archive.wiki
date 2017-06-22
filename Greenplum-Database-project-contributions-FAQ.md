Here are answers to questions we are asked about contributing to the Greenplum Database project. If you have a question not addressed here, please contact us. 

## 1.	GENERAL QUESTIONS

### Q: WHAT IS GREENPLUM DATABASE?
A: Greenplum Database is an advanced, fully featured, open source data warehouse. It provides powerful and rapid analytics on petabyte scale data volumes. Uniquely geared toward big data analytics, Greenplum Database is powered by the world’s most advanced cost-based query optimizer, delivering high analytical query performance on large data volumes. Greenplum Database is based on the [PostgreSQL database](http://www.postgresql.org/) and is the open source core of Pivotal’s commercial software offering [Pivotal Greenplum](http://pivotal.io/big-data/pivotal-greenplum).

## 2.	LICENSE QUESTIONS
### Q: WHY DID YOU CHOOSE THE APACHE 2.0 LICENSE FOR GREENPLUM? 
A: The Apache License 2.0 is quickly becoming the default for our open source software. It is permissive like licenses such as BSD and MIT, but unlike the older permissive licenses, Apache 2.0 explicitly grants copyright and patent rights to the downstream user - eliminating  an ambiguity found in other licenses. 

### Q: WHAT ARE THE TERMS OF THE APACHE 2.0 LICENSE?
A: The [Apache License](http://choosealicense.com/licenses/apache-2.0/) is a permissive license similar to the [MIT License](http://choosealicense.com/licenses/mit/). Both let users do anything they want with your code as long as they provide attribution back and don’t hold you liable for use of that code, but Apache also provides an express grant of patent rights from contributors to users. This express patent license allows you to be more certain about what rights you are getting.

### Q: WHAT ARE THE TERMS OF THE POSTGRESQL LICENSE?
A: The [PostgreSQL License](http://www.postgresql.org/about/licence/) is a permissive license similar to the BSD License. The PostgreSQL License does not provide an express grant of patent rights from contributors to users. 

### Q: IS THE APACHE LICENSE COMPATIBLE WITH THE POSTGRESQL LICENSE?
A:  Yes. Both licenses are permissive licenses, including rights of commercial use, distribution, modification, and private use. The Apache Software Foundation [recognizes](http://www.apache.org/legal/resolved.html ) that PostgreSQL-licensed products may be included in Apache products. 

## 3.	CONTRIBUTION PROCESS QUESTIONS
### Q: WHAT ARE SOME WAYS TO CONTRIBUTE TO GREENPLUM DATABASE?
A: We are interested in all new potential contributions - no contribution is too small. There are several ways to get involved with Greenplum Database. 
  * Contribute to Greenplum Database Code. Do you have an idea for a new feature or bug fix for Greenplum? Please discuss in the gpdb-dev at greenplum dot org mailing list or make pull requests on Github.  Sharing these ideas helps made Greenplum better for everyone.
  * Tell us about your Greenplum experience. Use our gpdb-users at greenplum dot org mailing list to share any kind of questions related to installation, configuration, usage, product documentation or any other area you might need help. Feel free to send us your links to blogs and presentation so we can highlight them on greenplum.org. Alternatively you can also be part of the Greenplum discussion on [Stack Overflow](http://stackoverflow.com/questions/tagged/greenplum).
  * Be an Evangelist. Are you a Greenplum expert? Want to share your knowledge with others? We are a collaborative community that shares best practices.
  * Report Bugs. Write an email to gpdb-bugs at greenplum dot org.
  * Contribute to [Apache MADlib (incubating)](http://madlib.incubator.apache.org) Apache MADlib (incubating) is a SQL-based advanced analytics and machine learning library that works with Greenplum Database.

Follow the community rules for the Greenplum Database Trademarks. To ensure that the use of the Greenplum Database Trademarks will not lead to confusion, please follow the [Greenplum Database Trademark Guidelines](http://greenplum.org/GreenplumDatabaseTrademarkGuidelines.html).

### Q: DO I NEED TO SIGN ANYTHING IN ORDER TO CONTRIBUTE CODE TO GREENPLUM DATABASE?
A: Yes. Greenplum Database is released under the [Apache 2.0 open source license](http://www.apache.org/licenses/LICENSE-2.0). In order to contribute code to Greenplum Database, you need to sign either an [Individual Contributor License Agreement](http://greenplum.org/contributor_agreements/GPDB_Pivotal_ICLA.pdf) (aka “ICLA”) if you are an individual and/or a [Corporate Contributor License Agreement](http://greenplum.org/contributor_agreements/GPDB_Pivotal_CCLA.pdf) (aka “CCLA”) if you are  a company, which are both based on the contributor license agreements from the Apache Software Foundation. 

### Q: WHAT RIGHTS AM I GRANTING? 
A: The contributor license agreements grant certain intellectual property rights to Pivotal, for contributors’ protection as  contributors as well as for the protection of Pivotal and its users. The contributor license agreements do not change your rights to use your own contributions for any other purpose. Contributor license agreements are generally necessary so that the managers of the open source projects (foundations, Pivotal, etc.) have the ability to redistribute the collective contributions. For example, here, Pivotal would be able to contribute collective code from Greenplum Database to PostgreSQL. For more information about contributor license agreements and why they are necessary, see [here](http://oss-watch.ac.uk/resources/cla).  

## 4.	LICENSE COMPATIBILITY QUESTIONS
### Q: CAN GREENPLUM DATABASE CODE BE CONTRIBUTED TO OTHER OPEN SOURCE PROJECTS?
A: Yes. Greenplum code can be contributed to any project that uses a license compatible with Apache 2.0 -- and that is almost every open source license. All recipients of the code can reuse that code and get the benefit of a license to that code, as long as the user complies with the license terms and the terms of the applicable open source projects.

### Q: WHO CAN CONTRIBUTE GREENPLUM DATABASE CODE TO POSTGRESQL DATABASE?
A: Pivotal, and the specific code authors. The PostgreSQL community does not provide the option of bringing in code licensed under other compatible license types (like Apache 2.0), so any contributor to PostgreSQL must grant rights in the contributions under the PostgreSQL license. What that means is that Apache-licensed code can’t be contributed directly to the PostgreSQL project under the PostgreSQL license by someone other than the original authors (who have the right to re-license under different license types). Pivotal, as the recipient of rights under the CLAs, and the original authors, can submit Greenplum Database code to PostgreSQL under the PostgresSQL license.

### Q: CAN POSTGRESQL CODE BE INCORPORATED INTO GREENPLUM DATABASE?
A. Yes, under the terms and conditions of the [PostgreSQL License](http://www.postgresql.org/about/licence/), a permissive license that allows such contributions to be made (or the Apache 2.0 license if the non-Pivotal contributor is the original author of the patch), as long as the appropriate contributor license agreement(s) are in place.