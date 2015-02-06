Make sure you have an [Eclipse](http://eclipse.org/) with m2e and the [GPE](https://developers.google.com/eclipse/docs/getting_started#installing) installed. For checkstyle integration make sure to install [m2e-code-quality](http://m2e-code-quality.github.io/m2e-code-quality/site/).

1. git clone gwtbootstrap3, gwtbootstrap3-extras and gwtbootstrap3-demo into a folder.
2. You should probably rename gwtbootstrap3 to something like gwtbootstrap3-parent because otherwise there will be naming conflicts.
3. Right click in the Project/Package Explorer and choose `Import` -> `Maven` -> `Existing Maven Projects`.
4. `Browse` to the folder where you cloned the repositories.
5. `Finish`
6. Right click the gwtbootstrap3-demo and choose `Run As` -> `Web Application`