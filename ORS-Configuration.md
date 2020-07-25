

# ORS Configuration

Author: tlerios@marketcetera.com  
&#13;&#10;Since: 1.1.0  
&#13;&#10;Version: $Id: README.html 16154 2012-07-14 16:34:05Z colin $  

$License$


- - -
[
<h2>Index</h2>
&#13;&#10;]()[
]()

- []()[Configuration files](#configuration)
- [Architecture](#architecture)
- [Web services](#ws)
- [JMS services](#jms)
     
         
    - [JMS broker](#jms_broker)
        
         
    - [JMS producer/consumer](#jms_producer)
        
         
    

- [Brokers](#brokers)
     
         
    - [QuickFIX/J](#quickfixj)
        
         
    - [Filters](#filters)
        
         
    - [Broker selector](#selector)
        
         
    - [Multiple brokers](#mbrokers)
        
         
    

- [Database services](#database)
- [Logging](#logging)
- [JMX](#jmx)
- [Option Root Mapping](#optionRootMapping)



- - -
[
<h2>Configuration files</h2>
&#13;&#10;<p>When the ORS is started using the `runORS` script
(`runORS.sh` on UNIX and its variants
and `runORS.bat` on Windows), it looks for its
configuration in the `server.xml` file within
the `conf` subdirectory of the ORS installation.</p>
&#13;&#10;<p>The ORS can be minimally configured via `server.xml`,
which can instantiate all configuration objects. However, to keep that
one required file small and readable, the default configuration is
split across multiple Spring files, which `server.xml`
imports. Each such file covers a functionally distinct area of the
ORS, such as the configuration of brokers or the database. In more
depth, the default configuration uses a consistent pattern whereby
each functional area's configuration resides within files in a
subdirectory, and each subdirectory has a `main.xml` file
that imports all other files in that same subdirectory; to import the
contents of this subdirectory from files outside
it, `main.xml` alone is imported.</p>
&#13;&#10;<p>Besides clarity, another advantage of this configuration
partitioning is that the CLI script `orsadmin`
(`orsadmin.sh` on UNIX and its variants
and `orsadmin.bat` on Windows) may be configured without
duplicating configuration objects: instead, `cli.xml`
imports some of the same Spring files as `server.xml`.</p>
&#13;&#10;<p>Strictly speaking, this partitioning into multiple files and
overall organizational method is arbitrary, and the end-user may
change it at their own discretion; that said, a change in organization
is discouraged because it may complicate migration to later version of
the ORS.</p>
&#13;&#10;<p>In addition, via `properties.xml` imported
from `server.xml` (as well as from `cli.xml`),
part of the configuration is relegated into two standard Java
properties files: `default.properties`
and `user.properties`. These files define certain
name-value pairs, which then the Spring configuration files may
reference using the `${name}` syntax. It is also possible
for the values of other name-value pairs in these files to refer to
such names using the same `${name}` syntax. This technique
centralizes certain preferences that appear within multiple Spring
configuration beans, such as the ORS's host name, easing the task of
changing it.</p>
&#13;&#10;<p>Variable names, as well as the choice of which settings to relegate
into properties file, are again arbitrary, and the end-user may change
all this at their own discretion. It is also possible to eliminate the
properties files altogether, and place the values in-line within the
Spring files, e.g. replace sections such as</p>
&#13;&#10;<pre> &lt;property name="serverHost" value="${metc.ws.host}"/&gt;
</pre>
&#13;&#10;<p>with</p>
&#13;&#10;<pre> &lt;property name="serverHost" value="localhost"/&gt;
</pre>
&#13;&#10;<p>This approach may be cleaner for some end-users, but it also has
the drawback that certain key operational parameters may need to
appear in more than one place, thereby making changes harder.</p>
&#13;&#10;<p>The reason that two properties files are used, instead of one, is
that `user.properties` may override default values set in
`default.properties`. This makes it possible to start off
with a simple and minimal custom configuration
in `user.properties`, and gradually override additional
properties from `default.properties` as the end-user makes
further refinements to their installation, while retaining an easy way
to revert to the original defaults: just delete the overriding line
from `user.properties`, and the line in
`default.properties` will kick back in. Moreover, migration
to new ORS versions is easier as site-specific customizations are
limited to a single file, `user.properties`.</p>
&#13;&#10;&#13;&#10;<hr>]()[
<h2>Architecture</h2>
&#13;&#10;<p>In order to refine the ORS configuration, it is essential to
understand its core architectural elements.</p>
&#13;&#10;<p>The ORS serves two key roles in the Marketcetera universe:</p>
&#13;&#10;<ol>
&#13;&#10;<li><p>It is an intermediary between ORS Clients (embedded within
Photon, strategy agent, or other end-user applications) and brokerage
firms. The connection to ORS Clients is effected by a mix of <i>Web
Services (WS)</i> (for synchronous calls, such as broker status
queries) and <i>Java Messaging Services (JMS)</i> (for asynchronous
calls, such as optional notifications on broker status changes). The
connection to brokers is effected by QuickFIX/J, which can, in fact,
connect to any FIX-enabled counterparty; while these counterparties
can, in general, be arbitrary intermediaries in financial
transactions, the ORS refers to all of them
as <i>brokers</i>.</p></li>
&#13;&#10;<li><p>It is the gateway to the Marketcetera database for ORS
Clients. That is, via WS calls, ORS Clients may obtain persistent data
maintained by the ORS, e.g. past execution reports to populate
Photon's history when it starts up.</p></li>
&#13;&#10;</ol>
&#13;&#10;<p>Accordingly, each role has its own configuration, which we explore
separately in later sections.</p>
&#13;&#10;<p>In addition, part of the ORS configuration requires an
understanding of message flow through the ORS; in the context of the
ensuing discussion, <i>message</i> refers to trading instructions or
responses, and is not intended to encompass all the WS/JMS traffic in
which the ORS participates. Messages are delivered to the ORS from
either ORS Clients or from brokers:</p>
&#13;&#10;]()[
&#13;&#10;]()1. []()[Messages from ORS Clients are typically orders, cancellations,
    or replacements, which are intended for delivery to some broker. These
    messages are delivered to the ORS as either FIX Agnostic orders, or as
    escape-hatch FIX messages. The ORS chooses a broker for the message,
    using the ]()[broker selector](#selector), and then converts a
    FIX Agnostic order into a broker-specific FIX message. A
    [filter](#OrderFilter) is applied on the FIX message at
    that point (possibly leading to its rejection by the ORS), which is
    then modified by
    broker-specific [modifiers](#MessageModifier),
    [routes](#MessageRouteManager),
    and [pre-send (a.k.a. send-only)
    modifiers](#PreSendMessageModifier). The altered message is then sent to QuickFIX/J for
    delivery to a broker while the ORS persists and then sends an
    immediate ack to the appropriate ORS Clients
    (`PENDING_xxx`, where `<i>xxx</i>` is the
    desired operation such as `NEW`, `CANCEL`, or
    `REPLACE`).

1. In due time (though, rarely, before even the ORS can issue its
    immediate ack), the broker issues one or more formal responses; these
    are usually execution reports, such as a formal ack that an order was
    received, followed by a series of fills. Such messages from brokers,
    as well as most other messages received from brokers, are first
    [filtered](#MessageFilter) (which may lead to rejection of
    the broker's message), modified by
    broker-specific [response
    modifiers](#ResponseMessageModifier), and then routed to the ORS Clients.



The above is a rough outline of the ORS message flow. There are a
number of special cases and refinements (such as the generation of
rejections) that are beyond the scope of regular use and are not
covered here.


- - -
[
<h2>Web services</h2>
&#13;&#10;<p>The ORS WS configuration comprises the following settings:</p>
&#13;&#10;<ul>
&#13;&#10;<li><p>The WS hostname and port on which the ORS listens for WS
requests, usually `localhost` and `9000`,
respectively.</p>
&#13;&#10;<table border="1">
<tbody><tr>
<td>Spring</td>
<td>`SpringConfig.serverHost`</td>
<td>`server.xml`</td>
</tr>
<tr>
<td>Properties</td>
<td>`metc.ws.host`</td>
</tr>
<tr>
<td>Spring</td>
<td>`SpringConfig.serverPort`</td>
<td>`server.xml`</td>
</tr>
<tr>
<td>Properties</td>
<td>`metc.ws.port`</td>
</tr>
</tbody></table></li>
&#13;&#10;<li><p>The time interval, in seconds, during which the ORS must
receive a heartbeat from ORS Client (who sends one heartbeat every 5
seconds), or else the client's session is unilaterally terminated by
the ORS. This automatic termination prevents all future WS calls from
completing, results in rejection of all subsequent orders delivered
via JMS, and the ORS Client receives no further messages from the
ORS. That is usually `300` (5 minutes), or `-1`
(a sentinel value that disables unilateral session termination).</p>
&#13;&#10;<table border="1">
<tbody><tr>
<td>Spring</td>
<td>`SpringConfig.serverSessionLife`</td>
<td>`server.xml`</td>
</tr>
<tr>
<td>Properties</td>
<td>`metc.ws.session.life`</td>
</tr>
</tbody></table></li>
&#13;&#10;</ul>
&#13;&#10;&#13;&#10;<hr>]()[
<h2>JMS services</h2>
&#13;&#10;]()

[The ORS interacts with JMS services in two distinct ways: it
contains an ]()[embedded JMS broker](#jms_broker), and also
acts as a [JMS producer/consumer](#jms_producer).

The default configuration of the ORS uses Apache's ActiveMQ for all
JMS services (the broker, as well as the producer/consumer connection
factories), but that can be changed by altering the Spring
configuration files mentioned below.

[
<h3>JMS broker</h3>
&#13;&#10;<p>By default, the JMS broker is configurable via a minimal set of
properties: the name of the JAAS configuration file containing the
JAAS authentication domain `ors-amq-domain`, used by the
broker to authenticate producer/consumer connections, and the URL on
which the broker listens for standard (TCP) connections.</p>
&#13;&#10;<table border="1">
<tbody><tr>
<td>Spring</td>
<td>`BrokerService`</td>
<td>`messaging/broker.xml`</td>
</tr>
<tr>
<td>Properties</td>
<td>`java.security.auth.login.config`</td>
</tr>
<tr>
<td>Properties</td>
<td>`metc.jms.broker.url`</td>
</tr>
</tbody></table>
&#13;&#10;]()

[In `default.properties`, the WS
host `metc.ws.host` is used to define
`metc.jms.broker.url`; the WS host is also used in
`messaging/broker.xml` to define the URL on which the
broker listens for Stomp connections. By
default, `java.security.auth.login.config` points to
`messaging/login.config`. Detailed configuration of the
broker is possible via the properties of
the ]()[BrokerService](http://activemq.apache.org/maven/activemq-core/apidocs/org/apache/activemq/broker/BrokerService.html)
bean, as well as via the
URL's [TCP
transport options](http://activemq.apache.org/tcp-transport-reference.html).

&#13;&#10;&#13;&#10;[
]()
### [JMS producer/consumer]()
[
&#13;&#10;<p>As a JMS producer/consumer, the ORS is configured with an incoming
and an outgoing factory for JMS connections.</p>
&#13;&#10;<table border="1">
<tbody><tr>
<td>Spring</td>
<td>`SpringConfig.incomingConnectionFactory`</td>
<td>`server.xml`</td>
</tr>
<tr>
<td>Spring</td>
<td>`ActiveMQConnectionFactory`</td>
<td>`messaging/client.xml`</td>
</tr>
<tr>
<td>Spring</td>
<td>`SpringConfig.outgoingConnectionFactory`</td>
<td>`server.xml`</td>
</tr>
<tr>
<td>Spring</td>
<td>`PooledConnectionFactory`</td>
<td>`messaging/client.xml`</td>
</tr>
</tbody></table>
&#13;&#10;<p>The factories rely on two Spring beans, named
`runtimeUsername` and `runtimePassword`, for the
JMS broker authentication credentials used by the ORS in its role as
JMS producer/consumer. These beans are defined at run-time by the ORS,
which obtains the credentials from properties (below), the
command-line (via the `-u` and `-p` switches),
or the console. By default, the credentials come from the following
properties:</p>
&#13;&#10;<table border="1">
<tbody><tr>
<td>Properties</td>
<td>`metc.amq.user`</td>
</tr>
<tr>
<td>Properties</td>
<td>`metc.amq.password`</td>
</tr>
</tbody></table>
&#13;&#10;<p>However, they may be overridden on the ORS command-line; or, their
definitions in the property files can be removed (or commented out),
in which case the ORS will either look for the credentials on the
command-line, or, if absent, will prompt for them on the console. This
run-time resolution of authentication credentials requires that the
list of properties files be defined in a bean named
`propertiesFiles` (by default, this bean is defined in
`properties.xml`).</p>
&#13;&#10;]()

[Detailed configuration of the producer/consumer connection
factories is possible via the properties of the beans above:
]()[ActiveMQConnectionFactory](http://activemq.apache.org/maven/activemq-core/apidocs/org/apache/activemq/spring/ActiveMQConnectionFactory.html)
and [PooledConnectionFactory](http://activemq.apache.org/maven/activemq-core/apidocs/org/apache/activemq/pool/PooledConnectionFactory.html).


- - -
[
<h2>Brokers</h2>
&#13;&#10;<p>The ORS broker configuration has multiple parts:</p>
&#13;&#10;]()[
&#13;&#10;]()

- []()
    
    [The ]()[QuickFIX/J](#quickfixj) configuration of the
    brokers, which is two-level: QuickFIX/J session settings that apply to
    all brokers, and QuickFIX/J session descriptors that apply to each
    broker (and may override the session settings). Also, alongside the
    QuickFIX/J configuration, some additional non-QuickFIX/J configuration
    takes place (such as setting broker names and IDs).

- The configuration of [filters](#filters), some of
    which apply to all brokers, and some which are
    broker-specific.

- The [broker selector](#selector), which chooses a
    broker to direct incoming orders (for those orders that have no
    explicit broker), reaching the ORS from ORS Clients. The selector is
    most useful in the context of [multiple
    brokers.](#mbrokers)



[
<h3>QuickFIX/J</h3>
&#13;&#10;<p>These beans respectively set the brokers' QuickFIX/J session
settings, and the per-broker QuickFIX/J session descriptor:</p>
&#13;&#10;<table border="1">
<tbody><tr>
<td>Spring</td>
<td>`SpringSessionSettings.defaults`</td>
<td>`brokers/qsettings.xml`</td>
</tr>
<tr>
<td>Spring</td>
<td>`SpringSessionDescriptor.dictionary`</td>
<td>`brokers/broker/qdescriptor.xml`</td>
</tr>
</tbody></table>
&#13;&#10;]()

[In both cases, the property value is a map, whose property names
and values are defined by
the ]()[standard
QuickFIX/J configuration](http://www.quickfixj.org/quickfixj/usermanual/usage/configuration.html).

In general, the per-broker session descriptor inherits the property
name-value pairs of the session settings. However, two additional
pseudo-properties may be defined only in the session settings:

<table border="1">
<tbody><tr>
<td>QuickFIX/J pseudo-property</td>
<td>`metc.LogFactoryClass`</td>
<td>
 `quickfix.SLF4JLogFactory` (default)  

 `quickfix.FileLogFactory`  

 `quickfix.JdbcLogFactory`  

 `quickfix.ScreenLogFactory`
</td>
</tr>
<tr>
<td>QuickFIX/J pseudo-property</td>
<td>`metc.MessageStoreFactoryClass`</td>
<td>
 `quickfix.FileStoreFactory` (default)  

 `quickfix.JdbcStoreFactory`  

 `quickfix.SleepycatStoreFactory`
</td>
</tr>
</tbody></table>

Also, the standard session descriptor
property `DataDictionary` (possibly inherited from session
settings) may be assigned the pseudo-value
`metc.DefaultDataDictionary` which enables validation using
the default QuickFIX/J data dictionary appropriate for the descriptor's
FIX version.

For the end-user's convenience, the default configuration files
relegate the most common QuickFIX/J properties into these regular
properties (the QuickFIX/J properties are shown on the third column):

<table border="1">
<tbody><tr>
<td>Properties</td>
<td>`metc.broker.qf.begin.string`</td>
<td>`BeginString`</td>
</tr>
<tr>
<td>Properties</td>
<td>`metc.broker.qf.data.dictionary`</td>
<td>`DataDictionary`</td>
</tr>
<tr>
<td>Properties</td>
<td>`metc.broker.qf.sender.comp.id`</td>
<td>`SenderCompID`</td>
</tr>
<tr>
<td>Properties</td>
<td>`metc.broker.qf.target.comp.id`</td>
<td>`TargetCompID`</td>
</tr>
<tr>
<td>Properties</td>
<td>`metc.broker.qf.store`</td>
<td>`FileStorePath`</td>
</tr>
<tr>
<td>Properties</td>
<td>`metc.broker.qf.host`</td>
<td>`SocketConnectHost`</td>
</tr>
<tr>
<td>Properties</td>
<td>`metc.broker.qf.port`</td>
<td>`SocketConnectPort`</td>
</tr>
</tbody></table>

The QuickFIX/J settings are coupled to some non-QuickFIX/J settings
in both the session settings and descriptor via these bean
properties:

<table border="1">
<tbody><tr>
<td>Spring</td>
<td>`SpringBrokers.settings`</td>
<td>`brokers/main.xml`</td>
</tr>
<tr>
<td>Spring</td>
<td>`SpringBroker.descriptor`</td>
<td>`brokers/broker/main.xml`</td>
</tr>
</tbody></table>

The per-broker non-QuickFIX/J settings include additional
properties: the broker's name and id, which are both arbitrary strings
(the ID is best kept short), and [filters](#filters).

<table border="1">
<tbody><tr>
<td>Spring</td>
<td>`SpringBroker.name`</td>
<td>`brokers/broker/main.xml`</td>
</tr>
<tr>
<td>Properties</td>
<td>`metc.broker.name`</td>
</tr>
<tr>
<td>Spring</td>
<td>`SpringBroker.id`</td>
<td>`brokers/broker/main.xml`</td>
</tr>
<tr>
<td>Properties</td>
<td>`metc.broker.id`</td>
</tr>
</tbody></table>

Finally, the individual `SpringBroker` beans are coupled
to the `SpringBrokers` bean via this bean property:

<table border="1">
<tbody><tr>
<td>Spring</td>
<td>`SpringBrokers.brokers`</td>
<td>`brokers/main.xml`</td>
</tr>
</tbody></table>

[
<h3>Filters</h3>
&#13;&#10;<p>There are several filters that may be applied to traffic that goes
through the ORS; no filters are activated in the default
configuration.</p>
&#13;&#10;]()[
&#13;&#10;]()[
]()

- []()
    
    [An instance of the `OrderFilter` interface may be
    applied to every message received by the ORS from ORS Clients
    (regardless of broker), after it has been translated into a
    broker-specific FIX form but before ]()[message
    modifiers](#MessageModifier) and [routes](#MessageRouteManager) are
    applied; if it rejects the message (its `assertAccepted()`
    method throws a `CoreException`), the ORS rejects the
    message in turn (and does not forward it to the broker).
    
    <table border="1">
    <tbody><tr>
    <td>Spring</td>
    <td>`SpringConfig.allowedOrders`</td>
    <td>`server.xml`</td>
    </tr>
    <tr>
    <td>Spring</td>
    <td>`OrderLimitFilter`</td>
    <td>`filters/allowed_orders.xml`</td>
    </tr>
    </tbody></table>
    
    A common choice for such a filter is `OrderLimitFilter`
    which specifies a set of order limits (minimum and maximum price,
    maximum quantity, and maximum notional); these checks are performed
    only if both the limit is set (i.e. non-null) and the message contains
    the relevant data (price, quantity, or both). In addition, the same
    filter can optionally reject market orders.
    
    <table border="1">
    <tbody><tr>
    <td>Spring</td>
    <td>`OrderLimitFilter.minPrice`</td>
    <td>`filters/allowed_orders.xml`</td>
    </tr>
    <tr>
    <td>Spring</td>
    <td>`OrderLimitFilter.maxPrice`</td>
    <td>`filters/allowed_orders.xml`</td>
    </tr>
    <tr>
    <td>Spring</td>
    <td>`OrderLimitFilter.maxQuantityPerOrder`</td>
    <td>`filters/allowed_orders.xml`</td>
    </tr>
    <tr>
    <td>Spring</td>
    <td>`OrderLimitFilter.maxNotionalPerOrder`</td>
    <td>`filters/allowed_orders.xml`</td>
    </tr>
    <tr>
    <td>Spring</td>
    <td>`OrderLimitFilter.disallowMarketOrders`</td>
    <td>`filters/allowed_orders.xml`</td>
    </tr>
    </tbody></table>
    
    The sample configuration of this filter is not enabled by default
    (the setting of the `allowedOrders` property is commented
    out).

[
]()

- []()
    
    [A sequence of `MessageModifier` implementations (in
    a list value that is assigned to the `messageModifiers`
    property of the `MessageModifierManager` bean) may be
    applied to every message received by the ORS after the destination
    broker has been selected but before
    the ]()[routes](#MessageRouteManager) are applied. This
    filter is specific to each broker.
    
    <table border="1">
    <tbody><tr>
    <td>Spring</td>
    <td>`SpringBroker.modifiers`</td>
    <td>`brokers/broker/main.xml`</td>
    </tr>
    <tr>
    <td>Spring</td>
    <td>`MessageModifierManager.messageModifiers`</td>
    <td>`brokers/broker/modifiers.xml`</td>
    </tr>
    <tr>
    <td>Spring</td>
    <td>`DefaultMessageModifier`</td>
    <td>`brokers/broker/modifiers.xml`</td>
    </tr>
    </tbody></table>
    
    A common choice for such a modifier
    is `DefaultMessageModifier` which specifies zero or more
    modifications to message header, body, and trailer fields that match a
    particular pattern. For each category, a map of modifications is
    assigned, and each modification has a key, which selects a field to be
    modified (possibly in some limited contexts only), and the value to
    which the field is set. The field selection can be as simple as a
    field tag alone, or a field tag followed by a context in parentheses;
    the context can be `app` (for all application messages),
    `admin` (for all session messages), `*` (for all
    messages; same as if no context is specified), or a letter/digit (for
    messages of that specific message type). So, for example, the
    modification keys `50` or `50(*)` with
    associated value `mySenderSubID` always add
    the `SenderSubID` field (whose tag is 50) equal
    to `mySenderSubID` into every message,
    while `50(A)` adds it only to the `Logon`
    message.
    
    <table border="1">
    <tbody><tr>
    <td>Spring</td>
    <td>`DefaultMessageModifier.headerFields`</td>
    <td>`brokers/broker/modifiers.xml`</td>
    </tr>
    <tr>
    <td>Spring</td>
    <td>`DefaultMessageModifier.msgFields`</td>
    <td>`brokers/broker/modifiers.xml`</td>
    </tr>
    <tr>
    <td>Spring</td>
    <td>`DefaultMessageModifier.trailerFields`</td>
    <td>`brokers/broker/modifiers.xml`</td>
    </tr>
    </tbody></table>
    
    The sample configuration of this filter is not enabled by default
    (the setting of the `modifiers` property is commented
    out).

[
]()

- []()
    
    [An instance of the `MessageRouteManager` class may
    be applied to every message received by the ORS after the destination
    broker has been selected and the ]()[message
    modifiers](#MessageModifier) have been applied. This filter is specific to each
    broker.
    
    <table border="1">
    <tbody><tr>
    <td>Spring</td>
    <td>`SpringBroker.routes`</td>
    <td>`brokers/broker/main.xml`</td>
    </tr>
    <tr>
    <td>Spring</td>
    <td>`MessageRouteManager`</td>
    <td>`brokers/broker/routes.xml`</td>
    </tr>
    </tbody></table>
    
    The filter's intent is to translate incoming symbols that include
    routing information (separated by `.`) into outgoing
    symbols without that information, while encoding the routing portion
    into FIX fields dedicated to such routing; note that such routing is
    effected by the broker and is wholly independent of the ORS's broker
    selection. The choice of the field that will contain the routing
    information can be either `field:57` (using the
    `TargetSubID` header field), `field:100` (using
    the `ExDestination` body field), or `field:128`
    (using the `DeliverToCompID` header field). A map pairs up
    the routing suffixes to values placed in the routing information
    field; for example, the entry key-value of
    (`N`,`SIGMA`) will translate a symbol such as
    `IBM.N` to `IBM` and set the routing information
    field to `SIGMA`.
    
    <table border="1">
    <tbody><tr>
    <td>Spring</td>
    <td>`MessageRouteManager.routeMethod`</td>
    <td>`brokers/broker/routes.xml`</td>
    </tr>
    <tr>
    <td>Spring</td>
    <td>`MessageRouteManager.routes`</td>
    <td>`brokers/broker/routes.xml`</td>
    </tr>
    </tbody></table>
    
    In addition to this core filtering, this filter can also split an
    incoming symbol into an outgoing `Symbol` field and an
    outgoing `SymbolSfx` field. This optional adjustment
    applies only to non-FOREX orders; the `/` character should
    be used within the incoming symbol to separate the symbol and
    suffix.
    
    <table border="1">
    <tbody><tr>
    <td>Spring</td>
    <td>`MessageRouteManager.separateSuffix`</td>
    <td>`brokers/broker/routes.xml`</td>
    </tr>
    </tbody></table>
    
    The sample configuration of this filter is not enabled by default
    (the setting of the `routes` property is commented
    out).

[
]()

- []()
    
    [A second sequence of `MessageModifier`
    implementations (in a list value that is assigned to
    the `messageModifiers` property of a
    second `MessageModifierManager` bean) may be applied to
    every message received by the ORS after
    the ]()[routes](#MessageRouteManager) are applied. This filter
    is specific to each broker. The difference between this sequence of
    modifiers, dubbed the <i>pre-send (a.k.a. send-only) modifiers</i> and
    the regular [message modifiers](#MessageModifier) above is
    that the changes made by the pre-send modifiers apply <b>only</b> to
    the copy of the message sent to the broker; the ORS ack is still
    created using the message as it stood after
    the [routes](#MessageRouteManager) are applied and before
    application of these pre-send modifiers.
    
    <table border="1">
    <tbody><tr>
    <td>Spring</td>
    <td>`SpringBroker.preSendModifiers`</td>
    <td>`brokers/broker/main.xml`</td>
    </tr>
    <tr>
    <td>Spring</td>
    <td>`MessageModifierManager.messageModifiers`</td>
    <td>`brokers/broker/ps_modifiers.xml`</td>
    </tr>
    <tr>
    <td>Spring</td>
    <td>`DefaultMessageModifier`</td>
    <td>`brokers/broker/ps_modifiers.xml`</td>
    </tr>
    </tbody></table>

[
<li><p>An instance of the `MessageFilter` interface may be
applied to every application message received by the ORS from any
broker, and if it rejects the message (its `isAccepted()`
method returns false), QuickFIX/J is notified of the rejection.</p>
&#13;&#10;<table border="1">
<tbody><tr>
<td>Spring</td>
<td>`SpringConfig.supportedMessages`</td>
<td>`server.xml`</td>
</tr>
<tr>
<td>Spring</td>
<td>`MessageTypeFilter`</td>
<td>`filters/supported_messages.xml`</td>
</tr>
</tbody></table>
&#13;&#10;<p>A common choice for such a filter is `MessageTypeFilter`
which accepts a message if its type is within a given set of messages
types. The acceptable types are all listed in a set; messages without
a type can be accepted or rejected.</p>
&#13;&#10;<table border="1">
<tbody><tr>
<td>Spring</td>
<td>`MessageTypeFilter.acceptedMessages`</td>
<td>`filters/supported_messages.xml`</td>
</tr>
<tr>
<td>Spring</td>
<td>`MessageTypeFilter.acceptUnknown`</td>
<td>`filters/supported_messages.xml`</td>
</tr>
</tbody></table>
&#13;&#10;<p>The sample configuration of this filter is not enabled by default
(the setting of the `supportedMessages` property is
commented out).</p></li>
&#13;&#10;]()[
]()

- []()
    
    [A third sequence of `MessageModifier`
    implementations (in a list value that is assigned to
    the `messageModifiers` property of a
    third `MessageModifierManager` bean) may be applied to
    every application message received by the ORS from any broker, and
    after the ]()[message filter](#MessageFilter) is applied. This
    filter is specific to each broker.
    
    <table border="1">
    <tbody><tr>
    <td>Spring</td>
    <td>`SpringBroker.responseModifiers`</td>
    <td>`brokers/broker/main.xml`</td>
    </tr>
    <tr>
    <td>Spring</td>
    <td>`MessageModifierManager.messageModifiers`</td>
    <td>`brokers/broker/resp_modifiers.xml`</td>
    </tr>
    <tr>
    <td>Spring</td>
    <td>`DefaultMessageModifier`</td>
    <td>`brokers/broker/resp_modifiers.xml`</td>
    </tr>
    </tbody></table>



#### MessageModifierManager

The `MessageModifierManager` bean is part of several
filters, as noted above. It is possible for advanced users to replace
the provided `MessageModifierManager` with a subclass that
overrides the

<pre>public void modifyMessage(RequestInfo info)
    throws I18NException
</pre>

method of `MessageModifierManager`. Consult the javadoc
of the `RequestInfo` class (and its package javadoc) for
additional insights on the information being made available to the
above method. Note that the above method can even go as far as
replacing the current QuickFIX/J message with another, completely
different, message.

[
<h3>Broker selector</h3>
&#13;&#10;<p>The broker selector object configures the broker selection
algorithm.</p>
&#13;&#10;<table border="1">
<tbody><tr>
<td>Spring</td>
<td>`SpringConfig.selector`</td>
<td>`server.xml`</td>
</tr>
<tr>
<td>Spring</td>
<td>`SpringSelector`</td>
<td>`brokers/selector.xml`</td>
</tr>
</tbody></table>
&#13;&#10;<p>The selector comprises an ordered list of selector entries
(instances of `SpringSelectorEntry`), and a default broker
(a bean reference to the appropriate `SpringBroker`
bean). Both are optional.</p>
&#13;&#10;<table border="1">
<tbody><tr>
<td>Spring</td>
<td>`SpringSelector.entries`</td>
<td>`brokers/selector.xml`</td>
</tr>
<tr>
<td>Spring</td>
<td>`SpringSelector.defaultBroker`</td>
<td>`brokers/selector.xml`</td>
</tr>
</tbody></table>
&#13;&#10;<p>Broker selection works as follows:</p>
&#13;&#10;<ol>
&#13;&#10;<li><p>If the incoming order has a broker ID, use the broker with that
ID, and conclude the broker selection.</p></li>
&#13;&#10;<li><p>Otherwise, go down the list of selector entries (if any) until
a matching entry is found: a matching entry is one whose required
security type (a string such as `CS` for Common Stock
or `OPT` for options) matches that of the order.</p>
&#13;&#10;<table border="1">
<tbody><tr>
<td>Spring</td>
<td>`SpringSelectorEntry.targetType`</td>
<td>`brokers/selector.xml`</td>
</tr>
</tbody></table>
&#13;&#10;<p>If the entry's required broker (a bean reference to the appropriate
`SpringBroker` bean) is available (online), then use that
broker and conclude the broker selection.</p>
&#13;&#10;<table border="1">
<tbody><tr>
<td>Spring</td>
<td>`SpringSelectorEntry.broker`</td>
<td>`brokers/selector.xml`</td>
</tr>
</tbody></table>
&#13;&#10;<p>If it is not available, then: if the entry's optional
`skipIfUnavailable` flag is true, skip that entry and
continue the search for a matching entry.</p>
&#13;&#10;<table border="1">
<tbody><tr>
<td>Spring</td>
<td>`SpringSelectorEntry.skipIfUnavailable`</td>
<td>`brokers/selector.xml`</td>
</tr>
</tbody></table>
&#13;&#10;<p>Otherwise, if the entry's `skipIfUnavailable` flag is
false (or missing), reject the order (and conclude the broker
selection).</p></li>
&#13;&#10;<li><p>If there is no match, use the default broker (which implies
rejection and conclusion of the broker selection if that broker is
unavailable). And if there is no default broker, reject the order (and
conclude the broker selection).</p></li>
&#13;&#10;</ol>
&#13;&#10;<p>This selection algorithm supports several common scenarios:</p>
&#13;&#10;<ul>
&#13;&#10;<li><p>No list; no default broker. All orders are required to specify
a broker.</p></li>
&#13;&#10;<li><p>No list; the default broker is set to the one and only broker
defined in the ORS. Thus, no orders need to carry an explicit broker,
and the one system broker (the <i>primary</i> broker) is where all
orders go. This is the default configuration.</p></li>
&#13;&#10;<li><p>A list where all common stock orders are directed to one broker
and all option orders are directed to another broker; no default
broker. This is a simple scenario where the same broker is always used
for each security type.</p></li>
&#13;&#10;<li><p>A list where all common stock orders go to broker <i>A</i>, if
available, and broker <i>B</i> otherwise (i.e. there are two selector
entries, both with the common stock security type, but the first has
broker <i>A</i> and `skipIfUnavailable` set to true while
the second has broker <i>B</i> and `skipIfUnavailable` set
to false). Because broker <i>A</i> charges less than broker <i>B</i>,
but is unreliable (or unavailable by design) during parts of the day,
we want to select broker <i>A</i> for common stock orders, if
possible, and broker <i>B</i> otherwise; if broker <i>B</i> is also
unavailable, then the order is rejected.</p></li>
&#13;&#10;</ul>
&#13;&#10;]()[
<h3>Multiple brokers</h3>
&#13;&#10;<p>A common alternative to the default configuration is to define
multiple broker configurations. To this end, follow these steps:</p>
&#13;&#10;<ol>
&#13;&#10;<li><p>Rename the `brokers/broker` directory
into `brokers/broker1`, and create a new
directory `brokers/broker2`. Populate the new directory
with files that mirror those of
`brokers/broker1`. Similarly, you can create additional directories
for more brokers.</p></li>
&#13;&#10;<li><p>In the files inside each broker directory, specify the desired
settings for each broker, incl. the QuickFIX/J session descriptor. You
can either specify the settings in-line, or use new properties such as
`metc.broker2.qf.begin.string`,
`metc.broker2.qf.data.dictionary`, etc., relagating their
values into `default.properties` or
`user.properties` (and, while doing so, possibly replace the
definitions as well as all uses of standard properties such as
`metc.broker.qf.begin.string` with
`metc.broker1.qf.begin.string`).</p></li>
&#13;&#10;<li><p>Edit `brokers/main.xml` to import all the
`brokers/broker*/main.xml` files, as well as add all the
`SpringBroker` beans of all the brokers onto the list value of the
`brokers` property of the `SpringBrokers` bean.</p></li>
&#13;&#10;<li><p>Edit the selector's configuration to reflect your desired
broker selection logic.</p></li>
&#13;&#10;</ol>
&#13;&#10;&#13;&#10;<hr>]()[
<h2>Database services</h2>
&#13;&#10;<p>The database connection of the ORS is setup via</p>
&#13;&#10;<table border="1">
<tbody><tr>
<td>Spring</td>
<td>`ComboPooledDataSource`</td>
<td>`db/db.xml`</td>
</tr>
</tbody></table>
&#13;&#10;]()

[This bean's
]()[properties](http://www.mchange.com/projects/c3p0/index.html#configuration_properties) can be further modified by the end-user.
 
By default, this bean relegates its key settings to properties that
define the class of the database JDBC driver, the credentials used to
connect to the database, the size of the JDBC connection pool, and the
JDBC connection URL.

<table border="1">
<tbody><tr>
<td>Properties</td>
<td>`metc.jdbc.driver`</td>
</tr>
<tr>
<td>Properties</td>
<td>`metc.jdbc.user`</td>
</tr>
<tr>
<td>Properties</td>
<td>`metc.jdbc.password`</td>
</tr>
<tr>
<td>Properties</td>
<td>`metc.jdbc.pool.size`</td>
</tr>
<tr>
<td>Properties</td>
<td>`metc.jdbc.url`</td>
</tr>
</tbody></table>

Also by default, an embedded MySQL database is used for database
services. If the end-user decides to retain MySQL, the ORS connection
to it can be configured
by [altering
the URL property above](http://dev.mysql.com/doc/refman/5.1/en/connector-j-reference-configuration-properties.html) (or edit the
`ComboPooledDataSource.jdbcUrl` bean property
directly).

Again by default, the Java persistence implementation
(object-relational mapper) the ORS uses is Hibernate. Both the choice
of database and that of a persistence implementation can be changed
via `db/vendors.xml`.

Additional beans in support of the object-relational mapping are
defined in `db/orm.xml`.

One of the tasks carried out by the database is assisting in the
generation of unique IDs (order IDs, execution IDs, etc.). The ID
generation factory is set via the following Spring bean, and the
default setting should suffice for most installations.

<table border="1">
<tbody><tr>
<td>Spring</td>
<td>`SpringConfig.IDFactory`</td>
<td>`server.xml`</td>
</tr>
</tbody></table>

Another aspect of the database operations concerns storage and
retrieval of historical data. This retrieval is made by default using
a simple and relatively reliable synchronous provider; alternative
providers, with different tradeoffs between performance and stability,
can be composed and deployed by the end-user.

<table border="1">
<tbody><tr>
<td>Spring</td>
<td>`SpringConfig.reportHistoryServices`</td>
<td>`server.xml`</td>
</tr>
</tbody></table>

Yet another aspect of the database operations is the caching
mechanism used to associate orders with actor and viewer IDs. Multiple
caching strategies are possible, and the default one provides a
reasonable balance between memory usage and performance.

<table border="1">
<tbody><tr>
<td>Spring</td>
<td>`SpringConfig.orderInfoCache`</td>
<td>`server.xml`</td>
</tr>
</tbody></table>


- - -
[
<h2>Logging</h2>
&#13;&#10;<p>The ORS relies largely on SLF4J for logging, which in turn, by
default, uses LOG4J; its configuration is stored in
`log4j/server.properties` (the logging configuration of the
CLI tool is in `log4j/cli.properties`). However, certain
third party components embedded in the ORS may not use SLF4J or LOG4J
for logging, and require configuration using their own custom
mechanisms.</p>
&#13;&#10;<p>While certifying a broker connection, the end-user may wish to
change to `DEBUG` the logging level of some logging
categories. The category</p>
&#13;&#10;<table border="1">
<tbody><tr>
<td>Category</td>
<td>`log4j.logger.org.marketcetera`</td>
</tr>
</tbody></table>
&#13;&#10;<p>will result in very verbose output (possibly excessively so). The
category</p>
&#13;&#10;<table border="1">
<tbody><tr>
<td>Category</td>
<td>`log4j.logger.org.marketcetera.ors`</td>
</tr>
</tbody></table>
&#13;&#10;<p>will show detailed logs on all traffic exchanged between the ORS,
ORS Clients, and brokers, and is probably best. If you want to include
heartbeats in these detailed logs, these categories' logging levels
should also be changed to `DEBUG` (the default for both is
`ERROR`):</p>
&#13;&#10;<table border="1">
<tbody><tr>
<td>Category</td>
<td>`log4j.logger.org.marketcetera.ors.brokers.Broker.HEARTBEATS`</td>
</tr>
<tr>
<td>Category</td>
<td>`log4j.logger.org.marketcetera.ors.QuickFIXApplication.HEARTBEATS`</td>
</tr>
</tbody></table>
&#13;&#10;]()

[Another handy logging category reveals currently active sessions:
if you want the ORS to report all active sessions whenever a change is
made to them (or whenever
the ]()[`syncSessions()` JMX call](#jmx) is made),
change to `DEBUG` the category

<table border="1">
<tbody><tr>
<td>Category</td>
<td>`log4j.logger.org.marketcetera.ors.UserManager`</td>
</tr>
</tbody></table>


- - -
[
<h2>JMX</h2>
&#13;&#10;]()

[Run-time JMX (<i>MBeans</i>) access is provided to the ORS,
incl. its embedded components which support
JMX: ]()[QuickFIX/J](http://www.quickfixj.org/confluence/display/qfj/JMX+Instrumentation),
[ActiveMQ](http://activemq.apache.org/jmx.html) (the JMS
implementation), [C3P0](http://www.mchange.com/projects/c3p0/index.html#jmx_configuration_and_management)
(the database connection pool), etc. The ORS itself provides two
operations via JMX, namely:



1. `sendPasswordReset()`, which changes the password used
    with a particular broker.

1. `syncSessions()`, which re-reads the contents of the
    database and updates the current ORS sessions accordingly
    (i.e. removing sessions for deleted users, or adding/removing delivery
    rules for sessions whose associated user experienced a change in their
    superuser status).



- - -
[
<h2>Option Root Mapping</h2>
<p>ORS provides means to carry out mapping between option root symbol to
its underlying symbol and vice-versa.
</p>
]()

[To enable ORS to carry out this function,
the mapping file (in CSV format) should be
]()[downloaded](http://www.optionsclearing.com/market/listed_products/default.jsp)
from the OCC website and copied into the ORS installation. The ORS configuration
should be updated to point to the mapping file location. 

The ORS mapping configuration comprises of the following settings.
<table border="1">
    <tbody><tr><td>Spring</td><td>`OptionRootUnderlyingMap.filename`</td><td>`server.xml`</td></tr>
    <tr><td>Properties</td><td>`metc.optionroot.map.file`</td></tr>
</tbody></table>

