I just recently setup the project and successfully ran it on a completely new workstation. So I figured I would outline the steps that I took. Keep in mind that I use Intellij IDEA, but a similar process should work for Eclipse and others.

1. git cloned GwtBootstrap3, GwtBootstrap3-Extras, GwtBootstrap3-Demo
2. mvn clean install on GwtBootstrap3
3. mvn clean install on GwtBootstrap3-Extras
4. mvn clean package on GwtBootstrap3-Demo
5. Import the GwtBootstrap3 pom.xml into IDEA
6. Go into project settings > modules > import module and select GwtBootstrap3-Extras pom.xml (make sure to auto import deps for maven)
7. Same step, but import GwtBootstrap3-Demo pom.xml
8. Add GwtBootstrap3 and GwtBootstrap3-Extras module as dependency to GwtBootstrap3-Demo
9. Add a run config (I purposely use an older version of FF to avoid SDM at the moment)
10. Make and run and enjoy!

Those are the steps that I had to take to get all three to work harmoniously together. Let us know if you have any problems!

Thanks!