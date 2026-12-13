+++
title = "People"
sort_by = "weight"
template = "people.html"
page_template = "person.html"

[extra]
# Groups are shown in this order; each person sets extra.group to one of these.
# Only these two groups get portraits. "Affiliated faculty" was taken off this list on 10 Dec 2026, so the hidden people files can never add head shots here.
groups = ["Co-Directors", "Steering Committee"]
# Groups named here get no label above their row (10 Dec 2026: the words "Steering Committee" were taken off the page).
unlabeled_groups = ["Steering Committee"]
# The link under the statement opens an email to join_email.
# ADAPT@virginia.edu is a shared mailbox. It was created and tested on 8 December 2026.
# The page has four parts, in this order (set in templates/people.html):
#   Leadership: the people files in this folder (Co-Directors and Steering Committee).
#   Project teams: names only, read from each project page (extra.team, or extra.lead if there is no team list).
#   Fellows: the sentence below, until fellows are hired.
#   Join ADAPT: the sentence and the email link below.
fellows_text = "ADAPT is recruiting its first cohort of postdoctoral fellows, and applications are due March 1, 2027. The fellows will be listed here when they join."
fellows_link = "/opportunities/postdoctoral/"
fellows_link_label = "About the fellowships"
join_text = "We welcome others who share these interests. Members of the mailing list receive announcements of seminars, events, and funding calls."
join_email = "ADAPT@virginia.edu"
join_label = "Join the ADAPT group and mailing list"
join_subject = "Join ADAPT"
+++

ADAPT is building a community of scientists at every career stage who study how living systems respond to change.
