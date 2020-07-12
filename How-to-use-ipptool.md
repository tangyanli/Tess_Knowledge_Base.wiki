https://www.pwg.org/ipp/ippguide.html<br>
https://www.pwg.org/ipp/everywhere.html<br>

# 打印JOB
## sample1
`$ ipptool -v -t -f ~/swap/TestData/A41L.pdf ipp://Canoncf9d6c.local:631/ipp/print print-job.test `<br>
`"print-job.test":`<br>
    `Print-Job:`<br>
        `attributes-charset (charset) = utf-8`<br>
        `attributes-natural-language (naturalLanguage) = en`<br>
        `printer-uri (uri) = ipp://Canoncf9d6c.local:631/ipp/print`<br>
        `requesting-user-name (nameWithoutLanguage) = tess`<br>
        `document-format (mimeMediaType) = application/pdf`<br>
        `copies (integer) = 1`<br>
    `Print file using Print-Job                                           [PASS]`<br>
        `RECEIVED: 257 bytes in response`<br>
        `status-code = successful-ok (successful-ok)`<br>
        `attributes-charset (charset) = utf-8`<br>
        `attributes-natural-language (naturalLanguage) = zh-cn`<br>
        `job-uri (uri) = ipp://Canoncf9d6c.local:631/ipp/print/job-10`<br>
        `job-id (integer) = 10`<br>
        `job-state (enum) = pending`<br>
        `job-state-reasons (keyword) = job-incoming`<br>
        `job-uuid (uri) = urn:uuid:1245a700-499f-11d5-8004-f4a997cf9d6c`<br>

## sample2<br>
`$ ipptool -v -t -f ./tess-print-job.test ipp://Canoncf9d6c.local:631/ipp/print print-job.test `<br>
`"print-job.test":`<br>
    `Print-Job:`<br>
        `attributes-charset (charset) = utf-8`<br>
        `attributes-natural-language (naturalLanguage) = en`<br>
        `printer-uri (uri) = ipp://Canoncf9d6c.local:631/ipp/print`<br>
        `requesting-user-name (nameWithoutLanguage) = tess`<br>
        `document-format (mimeMediaType) = application/octet-stream`<br>
        `copies (integer) = 1`<br>
    `Print file using Print-Job                                           [PASS]`<br>
        `RECEIVED: 257 bytes in response`<br>
        `status-code = successful-ok (successful-ok)`<br>
        `attributes-charset (charset) = utf-8`<br>
        `attributes-natural-language (naturalLanguage) = zh-cn`<br>
        `job-uri (uri) = ipp://Canoncf9d6c.local:631/ipp/print/job-11`<br>
        `job-id (integer) = 11`<br>
        `job-state (enum) = pending`<br>
        `job-state-reasons (keyword) = job-incoming`<br>
        `job-uuid (uri) = urn:uuid:30c719c0-499f-11d5-8004-f4a997cf9d6c`<br>

## sample3<br>
因为打印机不支持text/plain格式，所以这个一个打印失败的sample<br>
`$ ipptool -v -t -f ./tess-print-job.test -d filetype=text/plain ipp://Canoncf9d6c.local:631/ipp/print print-job.test `<br>
`"print-job.test":`<br>
    `Print-Job:`<br>
        `attributes-charset (charset) = utf-8`<br>
        `attributes-natural-language (naturalLanguage) = en`<br>
        `printer-uri (uri) = ipp://Canoncf9d6c.local:631/ipp/print`<br>
        `requesting-user-name (nameWithoutLanguage) = tess`<br>
        `document-format (mimeMediaType) = text/plain`<br>
        `copies (integer) = 1`<br>
    `Print file using Print-Job                                           [FAIL]`<br>
        `RECEIVED: 75 bytes in response`<br>
        `status-code = client-error-document-format-not-supported (client-error-document-format-not-supported)`<br>
        `attributes-charset (charset) = utf-8`<br>
        `attributes-natural-language (naturalLanguage) = zh-cn`<br>
        `EXPECTED: STATUS successful-ok (got client-error-document-format-not-supported)`<br>
        `EXPECTED: STATUS successful-ok-ignored-or-substituted-attributes (got client-error-document-format-not-supported)`<br>
        `EXPECTED: job-id`<br>
        `EXPECTED: job-uri`<br>


# 获取JOB的状态 <br>
`$ ipptool ipp://Canoncf9d6c.local:631/ipp/print get-completed-jobs.test` <br>
`job-id job-state job-name job-originating-user-name job-media-sheets-completed`<br>
`------ --------- -------- ------------------------- --------------------------`<br>
`11     completed          tess                      0                         `<br>
`10     completed          tess                      0                         `<br>
`9      completed          tess                      0                         `<br>
`8      aborted            tess                      0  `<br>

# 获取打印机能力 <br>
`$ ipptool -tI ipp://Canoncf9d6c.local:631/ipp/print ~/get-printer-attributes-suite.test.txt ` <br>
`"/home/tess/get-printer-attributes-suite.test.txt":`<br>
    `Get-Printer-Attributes (no requested-attributes)                     [PASS]`<br>
    `Get-Printer-Attributes (requested-attributes='all')                  [PASS]`<br>
    `Get-Printer-Attributes (requested-attributes='all','media-col-databa [PASS]`<br>
    `Get-Printer-Attributes (requested-attributes='none')                 [FAIL]`<br>
