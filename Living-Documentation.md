You should expect the documentation that you produce while doing Agile product management to differ greatly from documentation required in a waterfall SDLC.  This is largely due to the 2nd and 3rd core values stated in the [Agile Manifesto](http://agilemanifesto.org/).  

```
We value...
* Working software over comprehensive documentation  
* Collaboration over contract negotiation  
```

One approach to living these values is to produce documentation that is linked to versioned code or to dynamically generate your documentation using [[documentation tools]] such as the following:
* **[Swagger](https://swagger.io/)** for your backend API  
* **[Schema Spy](http://schemaspy.org/)** for your database  
* **[GitBook](https://www.gitbook.com/)** for publishing markdown files from GitHub  
* **[React DocGen](https://github.com/reactjs/react-docgen)** for creating documentation from your source code comments  
* **[Sphinx](http://www.sphinx-doc.org/en/stable/index.html)** for automated Python documentation
* **[PY Doc](https://github.com/python/cpython/blob/2.7/Lib/pydoc.py)** Generate Python documentation in HTML or text for interactive use
   
> Your documentation is living if it reflects the currently implemented release of software.  

A list of requirements, a workflow diagram, a database model, all of these can be produced as static documents that the developers work towards implementing as they have been written. If these documents remains as they did before the developers implemented them, then they are no longer living documentation and their value quickly diminishes. If the developers produced documentation as they developed so that automated tools could display what was implemented, then those statics documents will have come to life and can be replaced with documentation that forms a valuable part of the product.  

See also the "**[[Living Documentation Framework]]**"