# Annotations
### @Nullable
Used to annotate that a parameter will accept null values. It is needed for code analyzer tools.

### @Inject
* generic Java specific annotation.
* Work like @Autowired.  
* @Autowired is spring specific but @Inject is generic
* Useful if you want to change IOC container (from Spring to Google Guice)