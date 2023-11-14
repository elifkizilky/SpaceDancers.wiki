# What we did

We were getting error because we were modifying the idle and hard timeout of initial match. So in the switch_features_handler, we add another function for that. The inital idle and hard timeout should be set to 0 so that the flows not matching anything; matches that one to get in the flow table.

This is the function we add:

     def add_miss_entry_flow(self, datapath, priority, match, actions, buffer_id=None):
        ofproto = datapath.ofproto
        parser = datapath.ofproto_parser

        inst = [parser.OFPInstructionActions(ofproto.OFPIT_APPLY_ACTIONS,
                                             actions)]
        flags = ofproto.OFPFF_SEND_FLOW_REM
        if buffer_id:
            mod = parser.OFPFlowMod(datapath=datapath, buffer_id=buffer_id,
                                    idle_timeout=0, hard_timeout=0, priority=priority, match=match,
                                    instructions=inst, flags= flags)
        else:
            mod = parser.OFPFlowMod(datapath=datapath, priority=priority,
                                    idle_timeout=0, hard_timeout=0, match=match, instructions=inst, flags= flags)
        datapath.send_msg(mod)

We are setting idle timeout and hard timeout in this function. To do this, we are setting flag as well: `flags = ofproto.OFPFF_SEND_FLOW_REM`

     def add_flow(self, datapath, priority, match, actions, buffer_id=None):
        ofproto = datapath.ofproto
        parser = datapath.ofproto_parser

        inst = [parser.OFPInstructionActions(ofproto.OFPIT_APPLY_ACTIONS,
                                             actions)]
        flags = ofproto.OFPFF_SEND_FLOW_REM
        if buffer_id:
            mod = parser.OFPFlowMod(datapath=datapath, buffer_id=buffer_id,
                                    idle_timeout=0, hard_timeout=5, priority=priority, match=match,
                                    instructions=inst, flags= flags)
        else:
            mod = parser.OFPFlowMod(datapath=datapath, priority=priority,
                                    idle_timeout=0, hard_timeout=5, match=match, instructions=inst, flags= flags)
        datapath.send_msg(mod)


At first, it tries to match the host and ports so it sends packet-ins, we can see them when we first initialize the mininet. It does not add them to the flow table so it is okay if you dont see the setted hard timeout first time 😄. 
In this code,` OFPP_FLOOD` works for that purpose.

        # install a flow to avoid packet_in next time
        if out_port != ofproto.OFPP_FLOOD: