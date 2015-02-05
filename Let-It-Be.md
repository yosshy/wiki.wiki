This is a blog post for OpenStack Advent Calendar 2014 Japan on Dec. 2.

I joined the OpenStack Summit 2014 Paris from Nov.13-17. It was my 3rd
participation of the OpenStack summit.

At the 1st keynote session on the 2nd day, Mark Collier, COO of the
OpenStack Foundation, introduced many kind of "distribution" in the
development and business of OpenStack.

In the session, he displayed some comparison between AWS and
OpenStack.  He said "The number of cloud services using OpenStack will
be more than AWS regions" at the OpenStack Summit 2013 HongKong, and
one year later, he showed a world map with points of AWS regions and
cloud services with OpenStack.

However, I noticed that there was a few OpenStack cloud services in
Japan. Especially, no public cloud using OpenStack in Japan.

Many recent-raising public IaaS providers focus to provide many
functions or high SLA for its uniqueness. So, they looks thinking that
it's not good for uniqueness to provide OpenStack capability as-is and
to be in a price war.

So, as far as I know, there is a few services providing OpenStack APIs in
Japan, and it is actually a kind of OpenStack-compatible ones. Because
it's difficult to provide cloud APIs, but I think they don't
understand the value of OpenStack APIs; can be used at both public and
private clouds and may be the de-facto standard of cloud APIs.

So, we can't get the advantage of cloud services using OpenStack
now. At the OpenStack Summit 2014 Atlanta, OpenStack Foundation shows
"DefCore" project, but there is no cloud service that fulfill the
OpenStack Core in Japan now.

But, it's a chance. Somebody will be able to say "we have **the first**
cloud service that fulfill OpenStack Core in Japan."

Say that you build a **normal** public IaaS with Nova, Keystone, Glance,
Horizon, and so on. They have so many functions and you have to limit
some functions to provide. However, users will get benefit from
non-modified OpenStack APIs because they can use OpenStack CLIs, cloud
management tools like Scalr or cloud API libraries like Libcloud.

If you built it, you don't have to build other regions because user
can select other services like your one as other regions. This is a
benefit of it.

Of course, using OpenStack as-is saves the building cost of the
services and makes service prices lower. Generally, providing common
services gives you price competition, so you need a clear goal for
service prices, and you exploit current resources like DCs, servers,
ops/monitoring systems as much as you can.

Actually, ISPs and e-commace companies like Rakuten are good to
provide OpenStack IaaS. They have DCs, servers, billing system and
user management/contract system OpenStack project lacks now. Oh,
Amazon is one of e-commace companies!