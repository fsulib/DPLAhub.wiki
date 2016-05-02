# REPOX investigations

## NCDHC
Email correspondence with Stepahnie Williams and Lisa Gregory 2016-04-21

1. Were there any hardware requirements specific to REPOX that had to be overcome?

  > Not exactly; we started out running it on Linux but moved to Windows, purely for local infrastructure management reasons. We do think it may have a little bit of a memory leak; to combat that we have it scheduled to reboot itself once a week.  That works for us because we're not using this for anything other than DPLA (and they only need to access it once every few months)--for what it's worth, we probably don't even need to do it that frequently.
 
2. How much time did you plan for deploying REPOX (configuration, testing, etc.)? Were your estimates sufficient?

  > Since it's Java-based, I was able to install and test it locally several times before we asked to have it put into production--it's been awhile, but I remember it being quite fast/painless.  
 
3. Did you have to make any changes to the REPOX code to address your specific needs?

  > No--I'm not a Java developer, so even if I wanted to, I'm not sure I could!  I understand it's been open sourced now, though, so changes could be easier than they might have been in the beginning?
 
4. How much staff time is devoted to maintaining the software and hardware running your production instance of REPOX?

  > Very very little, especially now that we have it rebooting once a week.  (Before that, we'd run into some weirdnesses every couple of months and had to ask our sysadmin to reboot manually). 
 
5. Has scaling the system to support more metadata contributors effected either your hardware or staffing obligations?

  > No--but we're keeping an eye on it.  For reference, we currently serve just under 500,000 records in 316 data sets, and the sets vary widely in number.  We were worried, since it does metadata transformations on the fly, but so far so good.  An important caveat is that DPLA is currently the only outside IP with access to our master feed; we locked it down thinking that was an easy way to eliminate bad traffic and that we'd open it up if anyone asked. So far, no one has. 

  > DPLA's harvester does hit the server pretty hard and that's one point that's worrisome--we don't have a good way to test what they throw at us, and if anything were to go wrong, we'd be out of the queue until the next round (which is usually several months). 

6. Our technology department is investigating moving some library services to a hosted computing network, such as Amazon Web Services. Is this something you have investigated, or do you know of anyone in the community I should talk to that is using this strategy?

  > We have not, but we'd love to hear what you discover!  We use S3 for backups and long-term storage, but haven't hosted any services with Amazon. 
 
7. Finally, has REPOX fit into your workflow as you imagined it would? Have you identified any software or hardware changes that could improve your work?
 
  > Yes--it definitely fits our model really well and apart from a few bugs here and there we're still happy with it. We've taken a pretty hands-off approach to cleaning up metadata, though, and if we were doing more editing I'm not sure it would be as good of a fit.  Some of its bugs have changed our workflows (i.e., it's not always reliable updating existing records--so when it's time for an update we just dump and reload all of a provider's data unless they've let us know a collection is static.)  That bug is tough to test--it's possible the new version has made improvements on this.

## ESDN
Telephone conversation with Chris Stanton and John Mignault 2016-04-25

* Run REPOX in two instances: 
    * staging & production
    * one production instance really is sufficient
        * DPLA uses exclusive rules for set harvesting - only harvest specified set names
        * REPOX set-tagging feature allows for workflow sorting
        * can't sync multiple instances of REPOX, changes made in staging must be repeated in prod (inefficient for work)
* REPOX vs. others
    * suggest a version close to 2.3.7 (stable)
    * Heidrun still too early in development
    * SubtleJack is interesting, but not interesting enough to make a switch yet
    * ultimately REPOX is the best out there for a combined aggregation client and server
        * QA tools (i.e. NHDHC DPLA PreCheck) & stats reporting are available as separately developed tools
        * Check other service-hub github accounts for all the XSL you may ever need (paraphrase)
* host their instances on AWS - T2 micro (?? unsure if I got that second part correct)
    * load has never been a problem
        * currently serve 242 total datasets
        * scaling problems would have arisen by now
        * heaviest load is from DPLA, but these are predictable and are planned for
