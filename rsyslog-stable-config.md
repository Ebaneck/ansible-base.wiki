Welcome to the ansible-base wiki!

rsyslog configuration debian 9

$template ElkFormat,"{{ auth_token }} <%pri%>%protocol-version% %timestamp:::date-rfc3339% %HOSTNAME% %syslogtag% - - - %msg%\n"
$MaxMessageSize 128k
$DefaultNetstreamDriverCAFile /opt/cert_file

ruleset(name = "elk-output") {
  action(type = "omfwd"
    protocol = "tcp"
    target = "{{ elk_ip }}"
    port = "10514"
    template = "ElkFormat"
    StreamDriver = "gtls"
    StreamDriverMode = "1"
    StreamDriverAuthMode = "anon"
    queue.type = "LinkedList"
    queue.spoolDirectory = "/var/spool/rsyslog"
    queue.fileName = "elk_stack"
    queue.highWatermark = "3000"
    queue.lowWatermark = "2000"
    queue.maxDiskSpace = "5g"
    queue.DequeueBatchSize = "5000"
    queue.size = "5000"
    queue.saveOnShutdown = "on"
    action.resumeretrycount = "-1"
    action.reportSuspension = "on"
    action.reportSuspensionContinuation = "on"
    action.resumeInterval = "1"
  )
}



$MaxMessageSize 128k
$template ElkFormat,"{{ auth_token }} <%pri%>%protocol-version% %timestamp:::date-rfc3339% %HOSTNAME% %syslogtag% - - - %msg%\n"
$DefaultNetstreamDriverCAFile /opt/cert-file
$DefaultNetstreamDriver gtls

$ActionSendStreamDriver gtls
$ActionSendStreamDriverMode 1
$ActionSendStreamDriverAuthMode anon
$ActionQueueType LinkedList
$WorkDirectory /var/spool/rsyslog
$ActionQueueFileName elk_stack
$ActionQueueHighWaterMark 3000
$ActionQueueLowWaterMark 2000
$ActionQueueMaxDiskSpace 5g
$ActionQueueDequeueBatchSize 5000
$ActionQueueSize 5000
$ActionQueueSaveOnShutdown on
$ActionResumeRetryCount -1
$ActionResumeInterval 1

*.*@@{{ elk_ip }}:10514;ElkFormat



