# Enable the AudioBackendRoute support

This series is for enabling the AudioBackendRoute support after
applying the patches of removing the Route PFW.

Before inroducing how to support the audio backend routes, 
let me describe the different audio components firstly by referring
to Android development doc.
    -Mix ports describe the possible config profiles for streams that can
     be opened at the audio HAL for playback and capture.
    -Device ports describe the devices that can be attached with their type
     (and optionally address and audio properties, if relevant).
    -Routes (new) is now separated from the mix port descriptor, enabling
     description of routes from device to device or stream to device.
audio backend route: a route from device to device
audio stream route: a route from stream to device.

Problem:
Before removing the Route PFW, both audio stream routes and audio 
backend routes were defined and controlled by the Route PFW.
The Route PFW converted the parameters to the applicable status
of the backend route or stream route.
For example:
1)Stream route
        supDomain: EavbMedia

            domain: Playback

                conf: Applicable
                    ALL
                        SelectedOutputDevices Includes Bus
                        OutputDeviceAddresses Includes Media
                        OutputFlags Includes Primary
                        AvbServiceState Is Ready

                    /Route/route_mgr/routes/eavb_media/stream_playback/
                    status/applicable = 1

                conf: NotApplicable
                    /Route/route_mgr/routes/eavb_media/stream_playback/
                    status/applicable = 0

2)Backend route
	supDomain: AuxStream

		supDomain: Capture

			confType: Yes
				AuxInSelected Is True

			domain: Applicable
				conf: Yes
					/Route/route_mgr/routes/aux_stream/
                    route_capture/status/applicable = 1

				conf: No
					/Route/route_mgr/routes/aux_stream/
                    route_capture/status/applicable = 0

Then the applicable status is converted to the disabling or
enabling of backend route or stream route in the AudioRouteManger
and Audio PFW. 
Removing the Route PFW causes two problems:

1) After removing the Route PFW, the ability of converting parameters
to applicable status of backend route is lost.

2) After removing the Route PFW, the mixPort element of
audio_policy_configuration.xml is parsed as AudioStreamRoute.
The name attribute of a mixPort element is used as the route
name. The name sharing is good enough for stream routes that
always have a mix port. However, backend routes have not mix
ports but DevicePorts since they don't go through the
AudioFlinger. So the backend routes don't have a name for
identification. In addition, The StreamRouteCollection of
AudioRouteManager also doesn't save the audio backend routes.
Consequently, the AudioRouteManger cannot control any backend
routes.


Solution:
In order to support the audio backend routes, this series adds the
name attribute in the route element of audio_policy_configuration.xml,
so user can explicitly define the name for a route, no mater it's a
stream route or backend route. We also introduce an AudiobackendRoute
class to describe an audio backend route. We also introduce the
AudioRoute, AudioPort, DevicePort and MixPort classes in this series,
in order to clearly describe the relationship of different audio
components.
Usually the audio backend routes are enabled/disabled by the setParameters
function. This function is invoked by the application layer. 
For example :
BT HFP
packages/apps/Bluetooth/src/com/android/bluetooth/hfpclient/
HeadsetClientStateMachine.java: sAudioManager.setParameters("hfp_enable=true")

This series adds a route attribute in the Parameter class and
parse the attribute from the criterion element in audio_criteria.xml. Adding
the route attribute means the parameter affects the route. When the parameter
is set by the AudioManager::setParameters, the AudioRouteManager enables or
disables the route affected by the parameter.

After applying the series, we also need to modify the audio config
files as following:
    a) Add all route elements supported by this platform in the 
    audio_policy_configuration.xml.
    For example:
            <route type="mix" name="Media"
                sink="Speaker,Headset" source="primary_output"/>
            <route type="dev" name="aux_route_speaker" sink="Speaker"
                source="Aux_In"/>


    b) Add the route attribute of criterion element in audio_criteria.xml.
    So the RouteManager can find the proper route when applying a
    criterion.
            <criterion name="AuxInSelected" type="BooleanType"
                default="False"
                parameter="aux_in_selected"
                mapping="false:False,true:True"
                route="aux_route_speaker"/>

    c) Add the supportedDevices attribute in the mixPort element of
    audio_policy_configuration.xml.

    d) Add a criterion_type element of RouteBackendType in 
    audio_criterion_types.xml. So the audio PFW can support
    the type of backend route
        <criterion_type name="RouteBackendType" type="inclusive"
        values="aux_route_speaker"/>

    e) Add criterion element of OpenedBackendRoute in audio_criteria.xml,
    in order to support the backend routes in audio PFW settings.
        <criterion name="OpenedBackendRoutes" type="RouteBackendType"
            default="none"/>

QA:
1)  Does the backend route follow the 5-step process of switching
route?
    Yes it does follow the 5-step process. Because the 5-steps process
    is controlled by the AudioRouteManger and Audio PFW. The 5-steps is
    not related with the Rout PFW. The AudioRouteManager executes the
    5-steps, when there is a route change. The Audio PFW defines the
    sequence of configuring the audio components.
    See the following source code:
        void AudioRouteManager::executeRouting()
        {
            ......
            executeMuteRoutingStage();

            executeDisableRoutingStage();

            executeConfigureRoutingStage();

            executeEnableRoutingStage();

            executeUnmuteRoutingStage();
        }
         
         void AudioRouteManager::executeMuteRoutingStage()
        {
            mPlatformState->setCriterion<Audio>(gRoutingStageCriterion, FlowMask);
            setRouteCriteriaForMute();
            mPlatformState->applyConfiguration<Audio>();
        }

       The 5 functions only invoke the Audio PFW functions. Previously
       the Route PFW is used to set the route status. In this series we
       modify the AudioRouteManager to set both stream route status and
       backend route status. So the backend route follows the 5-step
       process of switching.


History: 

V1 changes: 
  audio_hal: Add AudioRoute support

V2 changes:
  Split the patches and refine the comments.

  Add AudioRoute class
  Refine the RouteManagerConfig
  Rename the StreamRouteCollection to AudioRouteCollection
  Rename the StreamRouteConfig to MixPortConfig
  Add the AudioBackendRoute class
  Parse the route attribute from the criterion xmlNode

V3 changes:
  Split the patches and refine the comments.
  #1  audio_hal: Define the base class AudioPort
  #2  audio_hal: Define class MixPort
  #3  audio_hal: Define Class DevicePort
  #4  audio_hal: Replace the DevicePort with AudioPort
  #5  audio_hal: Define base class AudioRoute
  #6  audio_hal: Parse the name attribute of route element.
  #7  audio_hal: Add the supportedDevices attribute to mixPort element
  #8  audio_hal: Parse the sink and source ports of an audio route
  #9  audio_hal: Apply the AudioRoute class in AudioHal
  #10 audio_hal: Remove the StreamRouteFactory
  #11 audio_hal: Change the StreamRouteCollection to vector type
  #12 audio_hal: Rename StreamRouteCollection to AudioRouteCollection
  #13 audio_hal: Rename the StreamRouteConfig to MixPortConfig
  #14 audio_hal: Replace the Direction class with RouteType
  #15 audio_hal: Define the AudioBackendRoute class
  #16 audio_hal: Add BACKEND_ROUTE in RouteType
  #17 audio_hal: Check whether the backend Routes are changed
  #18 audio_hal: Apply the AudioBackendRoute class
  #19 audio_hal: Parse the route attribute from criterion element
  #20 audio_hal: Add the getRoute function into AudioRouteCollection
  #21 audio_hal: Enable/disable the audio backend routes

V4 changes:
  Refine the comments.
  Refine the patchset order.

  Merge V3 Patch#8,#9 -> V4 Patch#8 audio_hal: Apply the AudioRoute class in AudioHal
             

  Merge V3 Patch#14,#16,#17 -> V4 Patch#14 audio_hal: Add BACKEND_ROUTE in RouteType

  Merge V3 Patch#18,#21 -> V4 Patch#17 audio_hal: Apply the AudioBackendRoute class


