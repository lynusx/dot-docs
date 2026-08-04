---
title: RouteInformationReportingType
slug: RouteInformationReportingType-enum
---

The [Router]'s intention when it reports a new [RouteInformation] to the [RouteInformationProvider].

See also:

- [RouteInformationProvider.routerReportsNewRouteInformation]: which is called by the router when it has a new route information to report.

## 枚举值

### none
Router does not have a specific intention.

The router generates a new route information every time it detects route information may have change due to a rebuild. This is the default type if neither [Router.neglect] nor [Router.navigate] was used during the rebuild.

### neglect
The accompanying [RouteInformation] were generated during a [Router.neglect] call.

### navigate
The accompanying [RouteInformation] were generated during a [Router.navigate] call.

