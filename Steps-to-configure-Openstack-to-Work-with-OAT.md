1. Have openstack environment setup ready, with at least 2 compute nodes

2. Have OAT appraiser service ready on a server and add one compute node as trusted host

3. get certfile.cer with following command:
  openssl s_client -connect <hostname_of_oatservice>:8443 | tee /etc/nova/certfile.cer

4. You could check if the node was added as trusted successfully with command:
  curl --noproxy <hostname_of_oatservice> -v --cacert ./certfile.cer -H "Content-Type: application/json" -X POST -d '{"hosts":["<hostname_of_trusted_client>"]}' https://<hostname_of_oatservice>:8443/AttestationService/resources/PollHosts

5. Modify /etc/nova/nova.conf for the nova-scheduler host by adding following items:
  compute_scheduler_driver=nova.scheduler.filter_scheduler.FilterScheduler
  scheduler_available_filters=nova.scheduler.filters.standard_filters
  scheduler_default_filters=AvailabilityZoneFilter,RamFilter,ComputeFilter,TrustedFilter
  [trusted_computing]
  # attestation server name (string value)
  server=<ip_of_oatservice>
  # attestation server port (string value)
  port=8443
  # attestation web API URL (string value)
  api_url=/AttestationService/resources
  # attestation server Cert file for Identity verification
  server_ca_file=/etc/nova/certfile.cer
  # attestation authorization blob - must change (string value)
  attestation_auth_blob=oatoat
  # Attestation status cache valid period length (integer value)
  auth_timeout=60

6. Add a new flavor for trusted instance
  nova-manage flavor create m1.trusted 256 2 10 0 6 0 0
  nova-manage instance_type set_key m1.trusted trust:trusted_host trusted

7. Restart nova-scheduler and start a new instance with the new flavor
  nova --no-cache boot --flavor <id_of_newflavor> --image <image_id> --key_name <keypair> myinstance