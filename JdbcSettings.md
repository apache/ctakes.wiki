>$\textcolor{gray}{\textsf{// }}$
> <br/>
>$\textcolor{gray}{\textsf{//     The following are parameters that can be set for use by the JdbcNotesReader. }}$
> <br/>
>$\textcolor{gray}{\textsf{//     The settings below are examples and should be changed. }}$
> <br/>
>$\textcolor{gray}{\textsf{//     To use the JdbcNotesReader and your own settings, }}$
> <br/>
>$\textcolor{gray}{\textsf{//     copy this file, edit to your details, and add two lines to the top of your piper file: }}$
> <br/>
>$\textcolor{gray}{\textsf{//          load /my/dir/MyJdbcSettings.piper }}$
> <br/>
>$\textcolor{gray}{\textsf{//          reader jdbc.JdbcNotesReader }}$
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
>$\textcolor{gray}{\textsf{//  SQL statement to retrieve the document. }}$
> <br/>
>$\textcolor{violet}{\textsf{set}}$ SqlStatement=SELECT * FROM MY_TABLE <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Name of column that contains the document text. }}$
> <br/>
>$\textcolor{violet}{\textsf{set}}$ DocColumn=NOTE_TEXT <br/>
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
> <br/>
>$\textcolor{gray}{\textsf{//  JDBC decryptor ClassName.  This must be an implementation of org.apache.ctakes.core.cr.jdbc.Decryptor }}$
> <br/>
>$\textcolor{gray}{\textsf{// set DbDecryptor=org.apache.ctakes.core.cr.jdbc.PassThroughDecryptor }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Password for text decryption. }}$
> <br/>
>$\textcolor{gray}{\textsf{// set DecryptPass= }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Specifies column names that will be used to form a document ID. }}$
> <br/>
>$\textcolor{gray}{\textsf{// set IdColumns=PATIENT_ID,NOTE_ID }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Specifies delimiter used when document ID is built. }}$
> <br/>
>$\textcolor{gray}{\textsf{// set IdDelimiter=_ }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Name of column that contains the patient identifier. }}$
> <br/>
>$\textcolor{gray}{\textsf{// set PatientColumn=PATIENT_ID }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Name of column that contains the patient id.  This column should contain longs. }}$
> <br/>
>$\textcolor{gray}{\textsf{// set PatientIdColumn=PATIENT_NUM }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Name of column that contains the note type. }}$
> <br/>
>$\textcolor{gray}{\textsf{// set NoteTypeColumn= }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Name of column that contains the note subtype. }}$
> <br/>
>$\textcolor{gray}{\textsf{// set NoteSubtypeColumn= }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Name of column that contains the author specialty. }}$
> <br/>
>$\textcolor{gray}{\textsf{// set SpecialtyColumn= }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Name of column that contains the document standard. }}$
> <br/>
>$\textcolor{gray}{\textsf{// set StandardColumn= }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Name of column that contains the document instance id.  This column should contain longs. }}$
> <br/>
>$\textcolor{gray}{\textsf{// set InstanceIdColumn= }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Name of column that contains the document revision number.  This column should contain integers. }}$
> <br/>
>$\textcolor{gray}{\textsf{// set RevisionColumn= }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Name of column that contains the document revision date.  This column should contain dates. }}$
> <br/>
>$\textcolor{gray}{\textsf{// set RevisionDateColumn= }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Name of column that contains the document original date. }}$
> <br/>
>$\textcolor{gray}{\textsf{// set DateColumn= }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Name of column that contains the source institution. }}$
> <br/>
>$\textcolor{gray}{\textsf{// set InstituteColumn= }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Name of column that contains the encounter id. }}$
> <br/>
>$\textcolor{gray}{\textsf{// set EncounterIdColumn= }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Name of column that contains the patient birth date.  This column should contain dates. }}$
> <br/>
>$\textcolor{gray}{\textsf{// set BirthColumn= }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Name of column that contains the patient death date.  This column should contain dates. }}$
> <br/>
>$\textcolor{gray}{\textsf{// set DeathColumn= }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Name of column that contains the patient gender. }}$
> <br/>
>$\textcolor{gray}{\textsf{// set GenderColumn= }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Name of column that contains the patient first name. }}$
> <br/>
>$\textcolor{gray}{\textsf{// set FirstNameColumn= }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Name of column that contains the patient middle name. }}$
> <br/>
>$\textcolor{gray}{\textsf{// set MiddleNameColumn= }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Name of column that contains the patient last name. }}$
> <br/>
>$\textcolor{gray}{\textsf{// set LastNameColumn= }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Name of column that contains the patient first name soundex. }}$
> <br/>
>$\textcolor{gray}{\textsf{// set FirstSoundexColumn= }}$
> <br/>
> <br/>
>$\textcolor{gray}{\textsf{//  Name of column that contains the patient last name soundex. }}$
> <br/>
>$\textcolor{gray}{\textsf{// set LastSoundexColumn= }}$
> <br/>
> <br/>
