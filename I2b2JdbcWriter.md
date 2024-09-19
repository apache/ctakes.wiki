>$\textcolor{gray}{\textsf{// }}$
> <br/>
>$\textcolor{gray}{\textsf{//     The following are parameters that can be set for use by the I2b2JdbcWriter. }}$
> <br/>
>$\textcolor{gray}{\textsf{//     The settings below are examples and should be changed. }}$
> <br/>
>$\textcolor{gray}{\textsf{//     To use the I2b2JdbcWriter and your own settings, }}$
> <br/>
>$\textcolor{gray}{\textsf{//     copy this file, edit to your details, and add two lines to your piper file: }}$
> <br/>
>$\textcolor{gray}{\textsf{//          load /my/dir/MyI2b2Settings.piper }}$
> <br/>
>$\textcolor{gray}{\textsf{//          add jdbc.i2b2.I2b2JdbcWriter }}$
> <br/>
>$\textcolor{gray}{\textsf{// }}$
> <br/>
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//////////     Mandatory     ////////// }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  JDBC driver ClassName. }}$
> <br/>
>$\textcolor{violet}{\textsf{set}}$ DbDriver=com.ibm.db2.jcc.DB2Driver <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  JDBC URL that specifies database network location and name. }}$
> <br/>
>$\textcolor{violet}{\textsf{set}}$ DbUrl=jdbc:db2://localhost:0000/changeme <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Username for database authentication. }}$
> <br/>
>$\textcolor{violet}{\textsf{set}}$ DbUser=changeme <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Password for database authentication. }}$
> <br/>
>$\textcolor{violet}{\textsf{set}}$ DbPass=changeme <br/>
> <br/>
>$\textcolor{gray}{\textsf{// Name of the Observation_Fact table for writing output. }}$
> <br/>
>$\textcolor{violet}{\textsf{set}}$ FactOutputTable=changeme <br/>
> <br/>
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//////////     Optional     ////////// }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Flag that determines whether to keep JDBC connection open no matter what. }}$
> <br/>
>$\textcolor{gray}{\textsf{// set KeepAlive=true }}$
> <br/>
