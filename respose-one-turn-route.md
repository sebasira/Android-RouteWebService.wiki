This is just part of the response to a route with only one turn. The important here are the maneuvers. And also notice that in only has on LEG, because the route has no waypoints.

**QUERY:**

http://open.mapquestapi.com/directions/v2/route?key=Fmjtd%7Cluu82qurnq%2Can%3Do5-94ta1f&callback=renderAdvancedNarrative&outFormat=json&routeType=fastest&timeType=1&enhancedNarrative=false&shapeFormat=raw&generalize=0&locale=en_US&unit=m&from=-32.947443,-60.630304&to=-32.945859,-60.632354&drivingStyle=2&highwayEfficiency=21.0


![](http://open.mapquestapi.com/staticmap/v4/getmap?key=Fmjtd|luu82qurnq,an=o5-94ta1f&type=map&size=225,160&pois=purple-2,-32.946861,-60.632579,0,0|purple-3,-32.945884,-60.632273999999995,0,0|&center=-32.946372499999995,-60.632426499999994&zoom=13&rand=888169394&session=553794c8-02df-000e-02b7-0c95-00163e240e94)

**PARTIAL RESPONSE:**
´´´json
{
	"route":{
		"hasTollRoad":false,
		"computedWaypoints":[],
		"fuelUsed":0.04,
		"shape":{
			"maneuverIndexes":[0,3,5],
			"shapePoints":[
				-32.947406,-60.630294,
				-32.947383,-60.630378,
				-32.946861,-60.632579,
				-32.946861,-60.632579,
				-32.946395,-60.632438,
				-32.945884,-60.632274
				],
			
			
			
			
	"maneuvers":[{
		"signs":[],
		"index":0,
		"maneuverNotes":[],
		"direction":7,
		"narrative":"Start out going west on Santa Fe toward Buenos Aires.",
		"iconUrl":"http://content.mapquest.com/mqsite/turnsigns/icon-dirs-start_sm.gif",
		"distance":0.138,
		"time":27,
		"linkIds":[],
		"streets":["Santa Fe"],
		"attributes":0,
		"transportMode":"AUTO",
		"formattedTime":"00:00:27",
		"directionName":"West",
		"mapUrl":"http://open.mapquestapi.com/staticmap/v4/getmap?key=Fmjtd|luu82qurnq,an=o5-94ta1f&type=map&size=225,160&pois=purple-1,-32.947406,-60.630294,0,0|purple-2,-32.946861,-60.632579,0,0|&center=-32.9471335,-60.6314365&zoom=14&rand=888169394&session=553794c8-02df-000e-02b7-0c95-00163e240e94",
		"startPoint":{
			"lng":-60.630294,
			"lat":-32.947406
		},
		"turnType":0
	},{
		"signs":[],
		"index":1,
		"maneuverNotes":[],
		"direction":1,
		"narrative":"Turn right onto Buenos Aires.",
		"iconUrl":"http://content.mapquest.com/mqsite/turnsigns/rs_right_sm.gif",
		"distance":0.07,
		"time":13,
		"linkIds":[],
		"streets":["Buenos Aires"],
		"attributes":0,
		"transportMode":"AUTO",
		"formattedTime":"00:00:13",
		"directionName":"North",
		"mapUrl":"http://open.mapquestapi.com/staticmap/v4/getmap?key=Fmjtd|luu82qurnq,an=o5-94ta1f&type=map&size=225,160&pois=purple-2,-32.946861,-60.632579,0,0|purple-3,-32.945884,-60.632273999999995,0,0|&center=-32.946372499999995,-60.632426499999994&zoom=13&rand=888169394&session=553794c8-02df-000e-02b7-0c95-00163e240e94",
		"startPoint":{
			"lng":-60.632579,
			"lat":-32.946861
		},
		"turnType":2
	},{
		"signs":[],
		"index":2,
		"maneuverNotes":[],
		"direction":0,
		"narrative":"BUENOS AIRES 544.",
		"iconUrl":"http://content.mapquest.com/mqsite/turnsigns/icon-dirs-end_sm.gif",
		"distance":0,
		"time":0,
		"linkIds":[],
		"streets":[],
		"attributes":0,
		"transportMode":"AUTO",
		"formattedTime":"00:00:00",
		"directionName":"",
		"startPoint":{
			"lng":-60.632274,
			"lat":-32.945884
		},
		"turnType":-1
	}],
´´´