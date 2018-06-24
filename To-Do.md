# Ιούνιος 2018.

* Αφοσιωμένο script για deploy στο site. Εί δυνατό, με δυνατότητα roll-back.
* Σταθεροποίηση των αλλαγών που έχω τοπικά και ανέβασμα έστω και μερικών στο site.
* Δημιουργία και δημοσίευση του map-based κομματιού, με τοποθεσίες και μονοπάτια, δυνατότητα upload, mark, approve etc.


# 14 Μαρτίου 2016.
﻿
* να προτείνω το όνομα χρήστη (στο registration) να είναι με αγγλικά γράμματα

* ο συντάκτης να έχει και αντίστοιχο φάκελο (να δημιουργείται αυτόματα;)

* file manager, delete a file and rename another to same name, brings back the old file !!!!!!!!

* αν το ιστορικό δεν μπορεί να φανερώσει τις διαφορές, να μην στέλνεται email.

* [ok] στην εμφάνιση να μην εμφανίζονται μελλοντικές αναρτήσεις (να μπει CREATED_AT <= NOW())

* [θέλει ίδιο case] η μαζική μετονομασία δεν παίζει καλά, στο ΜΑΡΓΑΡΙΤΑ, όταν πχ το κάνεις rename σε ΒΙΟΛΕΤΑ

* [τα είπαμε] η ημερομηνία (της ανάρτησης ή αλλού) να μην επιτρέπει αν δεν μπορεί να το κάνει καλό parse (ήτοις 0 secs = 01/01/1970)

* εικονιδιάκι "back to top" fixed κάτω δεξιά, όπως στο popaganda.gr

* [ok] καταργούνται τα tags ΔΕΙΤΕ, ΑΚΟΥΣΤΕ. Θα χρησιμοποιούμε τα VIDEO, AUDIO.

* να φτιάξω το κουτάκι στο site, εγγραφείτε για ενημέρωση μέσω email, να στέλνει στο news-subscribe@volax.gr

* γιατί δεν μπορώ να φτιάξω list "team"

* να ρωτήσω αν παίρνει την βάση backup και πού

* να φτιάξουμε τελικά τις διαφορετικές εμφανίσεις ανά κατηγορία, μία εκ των οποίων θα είναι η σημερινή (μεταβλητό πλάτος, ανάλογα την ανάρτηση)


﻿
# Σεπτέμβριος 2015

* [ΟΚ] Ιστορικό αναρτήσεων, χάζεμα στο παρελθόν κλπ.
* [OK] Ψάξιμο για το stylesheet του CKEditor, ώστε να εμφανίζονται τα πράγματα κατά το δυνατόν όπως θα γίνουν.
* [ΟΚ] Να προτείνεται ο συγγραφέας και να αποθηκεύεται η επιλογή στο τέλος (οχι να γίνεται ο χρήστης)
* [ΟΚ] Ενιαία μορφή ημερομηνίας στα post infos.
* [OK] Στα διάφορα x-class του κειμένου, να μπει η περιγραφή τους (γαλάζιο, γκρι κλπ)
* [OK, αν και DDD γιατί είναι πολύ σκοτεινό] Χρώμα περιγράμματος των διαφόρων post-info στο c7c8ca ή σε επιλογή χρήστη.
* [OK] Η φόρμα προσθήκης σχολίου να κρυφτεί και να γίνεται slideDown()
* [OK] Το μενού να φτιάχνεται με ένα μόνο SELECT των κατηγοριών.
* [OK] Προχώρα τις μακροεντολές [download, gallery, post, category]
* [OK] Φτιάξιμο image browser στον CKeditor.
* [OK] Ο editor να γίνει component/widget ώστε να είναι παντού ο ίδιος.
* [OK] sitemaps XML file for google.
* [OK] Εύρεση ορφανών κατηγοριών, posts που δεν έχουν κατηγορία ή χρήστη ή που δεν υπάρχουν ή posts που έχουν κατηγορία που έχει υποκατηγορίες!!!
* [OK] Μαζική αναζήτηση των αναρτήσεων (εφόσον θα έχουμε backup ή με κάποιον τρόπο preview), ώστε να διορθώνουμε μαζικά URLs, εικόνες, κλπ
* [OK] Διόρθωση του captcha (τουλάχιστον σχολίων)
* [OK] Εύρεση ορφανών αρχείων!!!!
* [OK] Προχώρα τον έλεγχο εικόνων και links (και video, και audio, και downloads) των posts.
* [OK] Χρήστες register, login (using email or password), logout, myAccount, lostPassword, resetPassword, notifications, terminate, 
	authors, admins. Με επιβεβαίωση email.
	table: id, username, email, password, security_token, created_at, last_login_at, is_banned, email_confirmed, 
	we also need something to store preferences, like email_notifications etc.
	subscribeNewsletter, unsubscribeNewsLetter...
	-> register, attempt to login before confirm email, confirmEmail
	-> login, logout
	-> forgotPassword, email, changePassword
	-> myAccount, save
	-> terminate
* [OK] Εύρεση μη χρησιμοποιούμενων αρχείων
* [OK] φεύγει το "Αποθήκευση και Επιστροφή"
* [OK] εργαλεία από τις αναρτήσεις πάνε στο Εργαλεία
* [OK] βάζουμε tabs, τουλάχιστον ιστορικό και συζήτηση.
* [OK] validator στις αναρτήσεις ώστε να ανήκουν σε κατηγορία που να μην έχει υποκατηγορίες.
* [~oK] ολοκληρωμένο σύστημα ελέγχου εικόνων, αρχείων, links κλπ, ανά ανάρτηση, ανά αρχείο ή μαζικά.
* [OK] Να φύγει το "Αποθήκευση και επιστροφή"
* [OK] Tabs σε αναρτήσεις με διόρθωση / εμφάνιση / ιστορικό / συζήτηση / αρχεία-links κλπ
* [OK] Tabs σε κατηγορίες με διόρθωση / αναρτήσεις / υποκατηγορίες / πατρική κλπ
* [OK] Βελτίωση του text-comparer να συγκρίνει και προτάσεις που άλλαξαν.

* Φτιάξιμο route /authors, και /author/1-dvidos etc...

* Mailing list για ενημέρωση ενδιαφερομένων σε νέες αναρτήσεις....
  subscribe, unsubscribe, πιθανά με tinyLetter.com

* Φτιάξιμο του slide-menu στο mobile theme

* Φτιάξιμο του pagination στο mobile theme (γενικά να μπεί στο config -> parameters)

* Μακροεντολή [download]

* Τα tags να λαμβάνουν μόνο τα published. Να επανυπολογίζονται από το μηδέν.

* [ok] Μεταφορά σε νέο hosting

* Φτιάξιμο των ειδοποιήσεων email σε δημιουργίες, αποθηκεύσεις, διαγραφές αναρτήσεων,
  το postRevision να στέλνει το email...

* Φτιάξιμο css rules, css output και css stylesheets με βάση κανόνες, λίστες κλπ (βλέπε παρακάτω)
 
* Να φτιαχτεί χάρτης κλάσεων/ταυτοτήτων CSS και να φτιαχτούν εκ νέου κάποια css.

PC Layout:
	
Mobile Layout:
	theme similar to tvxs, with left sliding menu... both for wide and narrow...



lists inside homepage, a category, or listing posts by tag
	.post-page
	.expanded-post-list
	.compact-post-list
	.comment-list


.post  (.narrow, .medium, .wide)
	.masthead
	.title
	.content
	.post-info
	
.category
	.title
	.content
	
.comment
	.cid
	.author
	.content
	.time
	
.post-info
	(text)
	a
	

	