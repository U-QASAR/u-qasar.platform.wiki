# The following list provides some items for desirable changes and improvements to the platform 

* Enhanced inclusion of new adapters
* Implement a generic interface for the adapter measurements
* Performance enhancements (e.g. use AJAX whenever it makes sense)
* Transform services more UI-independent so that the GUI can be replaced by alternative solutions, e.g. for different terminal devices
* Enhanced failure management (e.g. for the adapters)
* Implement enhanced reporting functionalities
* Usability enhancements, e.g. implement drag & drop / context menu that would enable performing a set of operations with less clicks
* Simplify the GUI (maybe create a basic and an advanced version)
* Implement more fine-tuned user rights (now there's basically the administrator and the other users with restricted rights)
* The Dashboard Widgets could be implemented by using Google Charts instead of Wicked-Charts (an example exists already)
* Provide enhanced support to the user; more information about software metrics and the platform in general.
* Use some suitable library for managing computation formulas for Quality Project tree items
* Ability to define whether an ordinal metric is ascending regarding its quality improvement
* Enhancements of the formula editor 
  * Include much more functions (e.g. if statements & actions)
  * Increase easy-of-use/user-friendliness
* Ability to perform statistical analyses of data like e.g. regression analysis
* Introduction of a Decision Support System
* Improvement of the project management part: currently it is not really possible to control the progress of the project. The platform could include e.g. a Gantt-chart
* Suggestions of occurring problems should be enhanced 
* Porting the whole platform to work under Java 8 (and newer), Wildfly application server and Apache Wicket 7 etc.
* Instead of converting measurement data to Java objects and persisting those to the DB, it could be investigated whether it would be feasible to store the data as JSON (e.g. to CouchDB or MongoDB). 
