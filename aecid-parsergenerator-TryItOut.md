This section outlines two exemplary applications of the parser generator. The log data used for the demonstrations is from the AIT-LDSv1.1 (refer to Appx. \ref{ch:appendix-lds}). In particular, logs from the Exim agent as well as Audit log data were selected, because the events in these data sets occur in sufficiently high volume to be suited for automatic parser generation and are diverse enough to yield interesting parser trees that are representative for other real-world use cases.

Readers are encouraged to follow the experiments described in this section by running them on their own machines. The parser generator tool (V1.0.0) as well as sample log data, default configurations, and exemplary results are available online\footnote{\url{https://github.com/ait-aecid/aecid-parsergenerator}}\footnote{Note that the implementation of the aecid-parsergenerator demonstrated in this try-it-out includes new features that go beyond the theoretical discussions of the previous sections. In particular, the third rule stated in Sect. \ref{aecidpgrules} is updated to support combinations of static and variable nodes, and a branch similarity metric is used to merge nodes followed by similar sub-trees. Further details can be found in the repository of the aecid-parsergenerator.}. The log data sets provided in the repository contain small sets of randomly selected logs from different testbeds and time periods of normal behavior. This is reasonable, because running the parser generator on more complex data is likely to yield parsers that generalize well over many systems. The goal is to obtain a log parser that is able to process logs from all testbeds in a way that supports further analysis, while at the same time reducing the number of unparsed lines, i.e., log lines with syntaxes that do not fit the parser tree, to a minimum.

\subsection{Exim Mainlog}

The Exim Mainlog file used in this demonstration contains 12860 log lines. Figure \ref{fig:exim_logs} shows a section of the log file that contains several different events. As a starting point for running the parser generator, it is always reasonable to first inspect the raw logs in order to obtain a basic understanding of the log syntax as well as the diversity of events and tokens. 

\begin{trailer}{Try it out: Inspect Exim Mainlog file}
Print the first 9 lines of the Exim Mainlog file (cf. Fig. \ref{fig:exim_logs}) using the command:
\begin{verbatim}
head -n 9 data/in/mainlog
\end{verbatim}
and identify the occurring event types.
\end{trailer}

\begin{figure}
\centering
\begin{verbatim}
1: 2020-02-29 00:03:40 1j7pbY-0008Ht-Oi <= kelsey@mail.cup.com 
    U=www-data P=local S=2324 id=O82V79Bod2zWze3R@mail.cup.com
2: 2020-02-29 00:03:40 1j7pbY-0008Ht-Oi => latrice 
    <latrice@mail.cup.com> R=local_user T=mail_spool
3: 2020-02-29 00:03:40 1j7pbY-0008Ht-Oi => maile 
    <maile@mail.cup.com> R=local_user T=mail_spool
4: 2020-02-29 00:03:40 1j7pbY-0008Ht-Oi Completed
5: 2020-02-29 00:04:23 1j7pcF-0008Ic-AW <= karri@mail.cup.com 
    U=www-data P=local S=1370 id=sDEhVuP5_htB0eUC@mail.cup.com
6: 2020-02-29 00:04:23 1j7pcF-0008Ic-AW => georgie 
    <georgie@mail.cup.com> R=local_user T=mail_spool
7: 2020-02-29 00:04:23 1j7pcF-0008Ic-AW Completed
8: 2020-02-29 00:04:25 Start queue run: pid=31912
9: 2020-02-29 00:04:25 End queue run: pid=31912
\end{verbatim}
\caption{Sample lines from the Exim Mainlog file.}
\label{fig:exim_logs}
\end{figure}

Several important aspects are visible for the log data at hand: (i) Each log line is preceded by a timestamp, (ii) the token after the timestamps is either a fixed keyword for an event (``Start'' or ``End'') or an internal message ID that should be considered as a variable, (iii) incoming and outgoing message events are differentiated by the tokens ``<='' and ``=>'' respectively, and (iv) several key-value pairs exist that are separated by an equals sign, e.g., ``U=www-data'' and ``pid=31912''.

With this knowledge, it is possible to set the configuration of the parser generator. First, the timestamp should be neglected by the parser generator, since it is necessary to manually define a dedicated parsing element for the specific format of the timestamp. This is achieved by setting time\_stamp\_length=19. Next, to enable proper parsing of the lines, it is essential to define an appropriate set of delimiters used to tokenize the lines. According to aforementioned observations, the list should include whitespaces and equal signs and is further extended by angle brackets that are sometimes placed around mail addresses in the logs, i.e., delimiters = [' ', '=', '<', '>']. 

\begin{trailer}{Try it out: Run the parser generator on the Exim Mainlog file}
	The aforementioned observations were taken into account when configuring the default settings for the Exim Mainlog. Copy and review the default configuration using the commands:
	\begin{verbatim}
	cp configs/PGConfig_mainlog.py PGConfig.py
	cat PGConfig.py
	\end{verbatim}
	and start the script as follows:
	\begin{verbatim}
	python3 AECIDpg.py
	\end{verbatim}
	The parser generator outputs status information while running and further generates an AMiner parser in python code, a human-readable list of event templates, and a tree structure as text and visualization (requires configuration parameter ``visualize = True''). View them using the commands:
	\begin{verbatim}
	cat data/out/GeneratedParserModel.py 
	cat data/out/logTemplates.txt
	cat data/out/tree.txt
	\end{verbatim}
\end{trailer}

Figure \ref{fig:exim_templates} shows in each line one of the 7 different templates that were created. Note that paragraph symbols (\S) are used to indicate variables instead of the commonly used asterisks (*), because paragraph symbols hardly ever occur in log data. Convince yourself that all log lines displayed in Fig. \ref{fig:exim_logs} fit one of the templates.

\begin{figure}
\centering
\begin{Verbatim}[commandchars=\\\{\}]
1: Start queue run: pid=\S
2: End queue run: pid=\S
3: \S => \S <\S> R=local_user T=mail_spool
4: \S => \S <\S> R=\S T=address_file
5: \S <= \S U=\S P=local S=\S
6: \S <= \S U=\S P=local S=\S id=\S
7: \S Completed
\end{Verbatim}
\caption{Generated templates for the Exim Mainlog file.}
\label{fig:exim_templates}
\end{figure}

\begin{trailer}{Reflection: Token-based vs character-based templates}
While the parser generator presented in this chapter analyzes the tokens of log lines, the template generator from Chap. \ref{chap:4} used character-based string alignments to create patterns suitable for parsing logs. Compare the result of a token-based template generator from Fig. \ref{fig:exim_templates} with character-based templates in Fig. \ref{fig:exim_character_templates}. Clearly, character-based templates provide additional information, such as partial mail addresses and constant substrings within IDs. However, they are also more likely to be affected by random mismatches of substrings and tend to overfit the data. As pointed out in Chap. \ref{chap:2}, there is no clear preference to either token- or character-based parser generation, and the selection of an appropriate approach ultimately depends on the use case and log data at hand.
\end{trailer}

Figure \ref{fig:tree_exim} shows a graphical visualization of the parser tree. The green node represents the root node that connects all events and has to be replaced manually by a parsing model for the timestamp. Orange nodes represent fixed strings and blue nodes represent variables. Note that blue nodes were manually labeled for this plot in order to make it easier to understand their meaning.

\begin{figure}
	\centering
	\includegraphics[width=\linewidth]{07_parsergen/graphics/tree_exim.pdf}
	\caption{Visualization of the generated parser tree for the Exim Mainlog file.}
	\label{fig:tree_exim}
\end{figure}

\begin{trailer}{Try it out: Adapt list of delimiters}
	To understand the importance of delimiters, try to reduce the list to include only whitespace and analyze the results. For this, open the configuration file with any text editor, e.g.,
	\begin{verbatim}
	vim PGConfig.py
	\end{verbatim}
	and change the line:
	\begin{verbatim}
	delimiters = [' ', '=', '(', ')']
	\end{verbatim}
	to:
	\begin{verbatim}
	delimiters = [' ']
	\end{verbatim}
	Then run the parser generator again and review the results. The generated templates are of lower quality (i.e., less specific), because the parser generator was not able to differentiate between tokens of key-value pairs. Change the delimiter list back to its original setting to fix this issue.
\end{trailer}

Setting the thresholds $\theta_i$ is usually the most difficult part of configuring the parser generator. It is visible in the logs of Fig. \ref{fig:exim_logs} that the ``Start queue run'' and ``End queue run'' events occur less frequently in comparison to the variable tokens, and accordingly $\theta_1$ should be set to a relatively low value so that these tokens pass the check of Rule 1 and no variable is created. Each of these two events occurs in almost 1 in 20 lines and thus $\theta_1=0.05$ is set. Due to the fact that there are two such events and their combined relative frequencies must exceed $\theta_3$ to be added as static nodes, $\theta_3=0.1$ is set. Values for other $\theta_i$ are less relevant for this log data set and thus not discussed.

\begin{trailer}{Try it out: Adjust configured thresholds}
	Try to run the parser generator with a higher value for $\theta_3$, e.g., $\theta_3=0.2$. The expected behavior is that the ``Start'' and ``End'' tokens are merged to a variable, because their combined relative frequencies do not exceed $\theta_3$. Also try to change other $\theta_i$ and observe the changes of the resulting parser models. To do this, open the configuration file again using:
	\begin{verbatim}
	vim PGConfig.py
	\end{verbatim}
	and adapt any of the following parameters:
	\begin{verbatim}
	theta1 = 0.05 # Threshold for branches [0, 1]
	theta2 = 0.99 # Threshold for single child nodes [0, 1]
	theta3 = 0.1 # threshold for multiple child nodes [0, 1]
	theta4 = 0.0001 # Threshold for optional nodes [0, 1]
	theta5 = 0.0001 # Threshold for nodes with few lines [0, 1]
	theta6 = 0.001 # Threshold for opt. nodes in branches [0, 1]
	damping = 0.1 # Threshold damping factor [-inf, inf]
	merge_similarity = 0.8 # Threshold to merge branches [0, 1]
	\end{verbatim}
\end{trailer}

\subsection{Audit logs}

Similar to the logs of the Exim service, it is possible to differentiate between different Audit log events. The sample logs displayed in Fig. \ref{fig:audit_logs} make it clear that the ``type'' parameter at the beginning of each log line defines which key-value pairs will appear in the remainder of the line. It therefore makes sense to create a branch in the parser tree at this token. However, going through the log file in more detail shows that some event types appear much more infrequent than others. For example, the type ``USER\_AUTH'' only appears in 4 of the 20000 log lines. To avoid setting $\theta_1$ to such a small value and accept many unnecessary branches at other points of the tree, it is possible to specify a list of positions in the variable ``force\_var'' where the parser generator produces branches for all occurring tokens. Since the fixed string ``type'' is at position 0 and the equals sign is at position 1, the position 2 is appended to this list, i.e., ``force\_var = [2]''.

\begin{trailer}{Try it out: Run parser generator on Audit logs}
	As with the Exim Mainlog file, first view the first five lines of the log file for a manual analysis using the command:
	\begin{verbatim}
	head -n 5 data/in/mainlog
	\end{verbatim}
	and then copy and review the default configurations for Audit logs.
	\begin{verbatim}
	cp configs/PGConfig_audit.py PGConfig.py
	cat PGConfig.py
	\end{verbatim}
	Finally, start the parser generator script and then view the results as before.
	\begin{verbatim}
	python3 AECIDpg.py
	\end{verbatim}
\end{trailer}

\begin{figure}
\centering
\begin{verbatim}
1: type=SYSCALL msg=audit(1582963860.249:1302615): arch=c000003e syscall=2
    success=no exit=-20 a0=7fb7c57d8eb8 a1=80000 a2=1b6 a3=1 items=1
    ppid=21864 pid=26020 auid=4294967295 uid=33 gid=33 euid=33 suid=33
    fsuid=33 egid=33 sgid=33 fsgid=33 tty=(none) ses=4294967295
    comm="apache2" exe="/usr/sbin/apache2" key=(null)
2: type=PATH msg=audit(1582963860.249:1302615): item=0 name="/var/www/
    Okay/files/products/1_102.50x50.jpg/.htaccess" nametype=UNKNOWN
3: type=PROCTITLE msg=audit(1582963860.249:1302615): proctitle=2F7573722F7
4: type=SYSCALL msg=audit(1582963860.249:1302616): arch=c000003e syscall=2
    success=yes exit=17 a0=7fb7bc606c88 a1=80000 a2=0 a3=7ffe636af6f0
    items=1 ppid=21864 pid=26020 auid=4294967295 uid=33 gid=33 euid=33
    suid=33 fsuid=33 egid=33 sgid=33 fsgid=33 tty=(none) ses=4294967295
    comm="apache2" exe="/usr/sbin/apache2" key=(null)
5: type=PATH msg=audit(1582963860.249:1302616): item=0 name="/var/www/
    Okay/files/products/1_102.50x50.jpg" inode=398386 dev=fe:01 
    mode=0100644 ouid=33 ogid=33 rdev=00:00 nametype=NORMAL
\end{verbatim}
\caption{Sample Audit logs.}
\label{fig:audit_logs}
\end{figure}

Figure \ref{fig:audit_templates} shows the templates generated using the default configuration for Audit log data and Fig. \ref{fig:tree_audit} displays a visualization of the parser tree. Note that variable nodes were not manually labeled as in Fig. \ref{fig:tree_exim}, because the key-value structure of audit logs provide enough semantic information to understand the content of each variable. Reviewing and experimenting with the default configuration parameter values and especially $\theta_i$ is left as an exercise for the reader.

\begin{figure}
\centering
\begin{Verbatim}[commandchars=\\\{\}]
1: type=USER_AUTH msg=audit(\S): pid=\S uid=\S auid=\S ses=\S msg=
    'op=PAM:authentication acct=\S exe="/usr/lib/dovecot/auth"
    hostname=\S addr=\S terminal=dovecot res=success'
2: type=USER_ACCT msg=audit(\S): pid=\S uid=\S auid=\S ses=\S msg=
    'op=PAM:accounting acct=\S exe="/usr/lib/dovecot/auth"
    hostname=\S addr=\S terminal=dovecot res=success'
3: type=PROCTITLE msg=audit(\S): proctitle=\S
4: type=SOCKADDR msg=audit(\S): saddr=\S
5: type=SYSCALL msg=audit(\S): arch=c000003e syscall=\S success=\S
    exit=\S a0=\S a1=\S a2=\S a3=\S items=\S ppid=\S pid=\S auid=\S
    uid=\S gid=\S euid=\S suid=\S fsuid=\S egid=\S sgid=\S fsgid=\S
    tty=(none) ses=\S comm=\S exe=\S key=(null)
6: type=EXECVE msg=audit(\S): argc=\S a0=\S
7: type=EXECVE msg=audit(\S): argc=\S a0=\S a1="-w"
8: type=PATH msg=audit(\S): item=\S name=\S \S=\S
9: type=PATH msg=audit(\S): item=\S name=\S \S=\S dev=\S mode=\S
    ouid=\S ogid=\S rdev=\S nametype=\S nametype=\S
\end{Verbatim}
\caption{Generated templates for the Audit logs.}
\label{fig:audit_templates}
\end{figure}

%\onecolumn
\begin{figure}
\centering
%\begin{adjustbox}{scale=0.95,center}
\includegraphics[width=1.55\linewidth,angle=90]{07_parsergen/graphics/tree_audit.pdf}
%\end{adjustbox}
\caption{Visualization of the generated parser tree for the Audit log file.}
\label{fig:tree_audit}
\end{figure}

\begin{trailer}{Try it out: Parser improvements}
The last two event templates in Fig. \ref{fig:audit_templates} (lines 8. and 9.) both contain ``ยง=ยง'', which is different to all other key-value pairs where only the values were transformed to variables and keys remained static tokens. The two PATH type events (lines 2. and 5.) from Fig. \ref{fig:audit_logs} suggest that the keys ``nametype'' and ``inode'' were incorrectly merged to a variable by the parser generator. The reason for this is that both events are too similar, i.e., their similarity does not exceed the ``merge\_similarity'' threshold from the configuration. It is possible to fix this issue by increasing the threshold for merging two templates to a value larger than 1, however, this also introduces new problems. In particular, branches with few distinct tokens that are followed by similar nodes and should thus be merged, e.g., frequently occurring values following ``a3='', remain as static nodes rather than variables.
\end{trailer}
