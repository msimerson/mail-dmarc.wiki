By default, validating messages against Mail::DMARC does not save the validation information in the database.

For sites who choose to be DMARC reporters (in addition to validators), the application that call Mail::DMARC must also tell Mail::DMARC to store the report. In addition, something must call `dmarc_send_reports` once a day to send out the reports. Telling Mail::DMARC to save the reports can be done like this:

````
if ( $dmarc->has_valid_reporting_uri($pol->rua) ) {
    eval { $dmarc->save_aggregate(); };
}
````