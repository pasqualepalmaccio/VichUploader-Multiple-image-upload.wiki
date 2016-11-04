# VichUploader Multiple Image upload

In questo wiki scrivo come ho creato un Bundle per la gestione dei Media di un'applicazione.
Utilizzando VichUploader Bundle ho creato un piccolo Bundle per il caricamento di immagini in una directory
con riferimento in una Entity.

# Entity

`<?php

	namespace MediaBundle\Entity;

	use Doctrine\Common\Collections\ArrayCollection;

	use Doctrine\ORM\Mapping as ORM;
	use FOS\RestBundle\Controller\Annotations\Post;
	use Symfony\Component\HttpFoundation\File\File;
	use Vich\UploaderBundle\Mapping\Annotation as Vich;


	/**
	 * @ORM\Table
	 * @ORM\Entity
	 * @ORM\Entity(repositoryClass="MediaBundle\Repository\MediaRepository")
	 * @Vich\Uploadable
	 */
	class Media
	{
		/**
		 * @ORM\Id
		 * @ORM\Column(type="integer")
		 * @ORM\GeneratedValue(strategy="AUTO")
		 */
		private $id;


		/**
		 *
		 * @Vich\UploadableField(mapping="media_image", fileNameProperty="imageName")
		 * @var File
		 */
		private $imageFile;

		/**
		 * @ORM\Column(type="string", length=255)
		 * @var string
		 */
		private $imageName;

		/**
		 * @var \DateTime
		 *
		 * @ORM\Column(type="date", nullable=true)
		 */
		protected $update_at;

		/**
		 * @return int
		 */
		public function getId()
		{
			return $this->id;
		}


		/**
		 * If manually uploading a file (i.e. not using Symfony Form) ensure an instance
		 * of 'UploadedFile' is injected into this setter to trigger the  update. If this
		 * bundle's configuration parameter 'inject_on_load' is set to 'true' this setter
		 * must be able to accept an instance of 'File' as the bundle will inject one here
		 * during Doctrine hydration.
		 *
		 * @param File|\Symfony\Component\HttpFoundation\File\UploadedFile $image
		 *
		 * @return Media
		 */
		public function setImageFile(File $image = null)
		{
			$this->imageFile = $image;


			if ($image) {

				$this->update_at = new \DateTime();
			}

			return $this;

		}
		
		public function setImage($images)
		{

			foreach($images as $image){

				$this->setImageFile($image->getImageFile());

			}

		}
		/**
		 * @return File|null
		 */
		public function getImage()
		{
			return;
		}
		/**
		 * @return File|null
		 */
		public function getImageFile()
		{
			return $this->imageFile;
		}

		/**
		 * @param string $imageName
		 *
		 * @return Media
		 */
		public function setImageName($imageName)
		{
			$this->imageName = $imageName;

			return $this;
		}

		/**
		 * @return string|null
		 */
		public function getImageName()
		{
			return $this->imageName;
		}



		/**
		 * Set updateAt
		 *
		 * @param \DateTime $updateAt
		 *
		 * @return Media
		 */
		public function setUpdateAt($updateAt)
		{
			$this->update_at = $updateAt;

			return $this;
		}

		/**
		 * Get updateAt
		 *
		 * @return \DateTime
		 */
		public function getUpdateAt()
		{
			return $this->update_at;
		}

	}`
